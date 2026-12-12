# Home Server: Hosting Semua Project Portofolio

Guide ini menyiapkan home server `fairy-vearth` (ASUS VivoBook 14 X441MA, x86-64, Ubuntu Server 26.04 LTS) agar bisa menghosting banyak project portofolio di bawah domain `indraarianggi.xyz`: website ini di apex domain, project lain di subdomain seperti `todo.indraarianggi.xyz`.

`deploy/README.md` menjelaskan pipeline deploy khusus website ini. Dokumen ini satu tingkat di atasnya: fondasi server yang dipakai bersama oleh semua project, termasuk website ini.

## Daftar isi

1. [Arsitektur](#1-arsitektur)
2. [Persiapan hardware dan jaringan](#2-persiapan-hardware-dan-jaringan)
3. [Base OS dan hardening](#3-base-os-dan-hardening)
4. [Docker](#4-docker)
5. [Struktur direktori dan network](#5-struktur-direktori-dan-network)
6. [Edge proxy: satu Caddy untuk semua project](#6-edge-proxy-satu-caddy-untuk-semua-project)
7. [Cloudflare: domain dan Tunnel](#7-cloudflare-domain-dan-tunnel)
8. [Pola A: situs statis (website ini)](#8-pola-a-situs-statis-website-ini)
9. [Pola B: aplikasi dinamis (container)](#9-pola-b-aplikasi-dinamis-container)
10. [Database bersama](#10-database-bersama)
11. [Backup](#11-backup)
12. [Monitoring dan perawatan](#12-monitoring-dan-perawatan)
13. [Checklist menambah project baru](#13-checklist-menambah-project-baru)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Arsitektur

```mermaid
flowchart LR
  visitor[Pengunjung] --> edge["Cloudflare edge<br/>TLS, CDN, DDoS"]
  gha[GitHub Actions] -->|"Access service token"| edge
  edge -.->|"koneksi keluar dari server"| cfd

  subgraph server[Home server]
    cfd["cloudflared<br/>(systemd)"]
    cfd -->|"apex + *.indraarianggi.xyz"| caddy["Caddy edge<br/>127.0.0.1:8080"]
    cfd -->|"ssh.indraarianggi.xyz"| sshd[sshd]
    caddy -->|file_server| static["/srv/&lt;situs&gt;/site"]
    caddy -->|"reverse_proxy<br/>network: edge"| apps[Container aplikasi]
    apps -->|"network: db"| pg[(Postgres)]
    sshd -->|"forced command"| deploy["rrsync / redeploy"]
  end
```

Satu kalimat: semua traffic masuk lewat **Cloudflare Tunnel**, diteruskan ke **satu Caddy** yang memilih tujuan berdasarkan hostname, lalu Caddy menyajikan file statis langsung dari disk atau mem-proxy ke container aplikasi.

### Kenapa pilihan ini

| Keputusan | Alasan | Alternatif yang tidak dipilih |
|---|---|---|
| **Cloudflare Tunnel** untuk akses publik | Tidak perlu port forwarding, tetap jalan di belakang CGNAT (umum di ISP rumahan Indonesia), IP rumah tidak terekspos, TLS dan proteksi DDoS gratis di edge | Port forward 80/443 + Let's Encrypt: butuh IP publik, IP rumah terekspos, router harus dikonfigurasi |
| **Satu Caddy edge** untuk semua project | Satu proses melayani semua situs statis, routing per hostname dalam satu file yang bisa di-review, tidak ada pembukuan port per project | Satu web server per project: boros memori dan port. Traefik dengan label Docker: routing tersebar di banyak compose file |
| **Wildcard DNS** `*.indraarianggi.xyz` ke tunnel | Project baru cukup menambah satu blok Caddy, tanpa menyentuh DNS atau config tunnel | Satu record DNS per subdomain: lebih banyak langkah setiap project baru |
| **Build di GitHub Actions, server hanya menerima hasil** | Server tidak perlu Node, toolchain, atau CPU untuk build. Server tetap kecil dan bersih | Build di server (atau self-hosted runner): berbahaya untuk repo publik, dan memakan resource |
| **Docker Compose biasa** | Ringan, transparan, semua config ada di file teks | Coolify/Dokploy: nyaman, tapi memakan RAM tambahan dan menyembunyikan config di balik UI. k3s: berlebihan untuk satu node |

Prinsip keamanan yang dipegang di seluruh guide: **tidak ada port yang terbuka ke internet**. Semua port container di-bind ke `127.0.0.1`, dan satu-satunya jalur masuk dari luar adalah tunnel yang koneksinya dibuka dari dalam server.

### Konvensi nama

| Hal | Nilai |
|---|---|
| Domain | `indraarianggi.xyz` |
| Hostname server | `fairy-vearth` (juga dipakai sebagai nama tunnel Cloudflare) |
| User admin | `<admin>` (user yang dibuat saat instalasi Ubuntu) |
| User deploy | `deploy` |
| Config stack | `/opt/stack/` |
| Situs statis | `/srv/<domain>/site` |
| Hostname deploy | `ssh.indraarianggi.xyz` |
| Port edge | `127.0.0.1:8080` |

---

## 2. Persiapan hardware dan jaringan

Server ini adalah laptop **ASUS VivoBook 14 X441MA**, CPU 4 core hemat daya, RAM 3,3 GiB yang bisa dipakai, dan SSD 128 GB. Laptop punya satu keunggulan sebagai server, yaitu baterai yang berfungsi sebagai UPS bawaan. Tapi ada beberapa hal yang perlu diatur supaya laptop aman menyala 24/7.

### 2.1 Resource dan anggaran memori

Cek spesifikasi server:

```bash
nproc                                     # jumlah core CPU
lscpu | grep -E 'Model name|^CPU\(s\)'    # model CPU
free -h                                   # RAM dan swap
swapon --show                             # lokasi, ukuran, dan prioritas swap
lsblk -d -o NAME,ROTA,SIZE,MODEL          # disk; ROTA=0 berarti SSD, 1 berarti HDD
df -h /                                   # sisa ruang di partisi root
```

Hasil pengecekan di `fairy-vearth`:

| Resource | Nilai | Perintah |
|---|---|---|
| CPU | 4 core | `nproc` |
| RAM | 3,3 GiB (4 GB fisik, sebagian dipakai GPU terintegrasi) | `free -h` |
| Swap | 7,6 GiB di disk | `swapon --show` |
| Disk | SSD SATA 128 GB (`KYO-128GB`) | `lsblk -d -o NAME,ROTA,SIZE,MODEL` |

RAM adalah batas utama server ini, bukan CPU atau disk. Saat masih kosong, sistem sudah memakai sekitar 650 MiB. Anggaran memori yang dipakai di seluruh guide:

| Komponen                                      | Batas         | Keterangan                                                          |
| --------------------------------------------- | ------------- | ------------------------------------------------------------------- |
| OS, snap, Docker daemon, cloudflared          | \~0,8 GiB     | Tidak dibatasi, hasil ukur ditambah margin                          |
| Caddy edge                                    | 128 MiB       | `mem_limit` di [§6.1](#61-compose)                                  |
| Postgres bersama                              | 512 MiB       | `mem_limit` di [§10](#10-database-bersama)                          |
| Cadangan (page cache, backup restic, upgrade) | \~0,4 GiB     | Jangan dialokasikan                                                 |
| **Sisa untuk aplikasi**                       | **\~1,5 GiB** | Misalnya 3 aplikasi Next.js × 512 MiB, atau 5–6 API kecil × 256 MiB |

Setiap aplikasi baru wajib punya `mem_limit`, dan jumlah semua limit aplikasi sebaiknya tidak melebihi 1,5 GiB. Tanpa limit, satu aplikasi yang bocor memori bisa memicu OOM killer, dan yang dimatikan kernel bisa saja Postgres.

Setelah stack berjalan, pantau pemakaian sebenarnya dengan perintah di [§12, Cek resource](#cek-resource) dan sesuaikan anggaran ini jika perlu.

Keterbatasan ini juga alasan guide membangun semua project di GitHub Actions dan memakai satu Caddy serta satu Postgres untuk semua project. Build Astro atau Next.js sendiri bisa memakan lebih dari 1 GiB RAM.

Disk 128 GB cukup untuk banyak project, karena image Docker dibersihkan setiap redeploy dan ukuran log dibatasi ([§4](#4-docker), [§3.6](#36-batasi-ukuran-log-sistem)). Pastikan TRIM SSD aktif (bawaan Ubuntu, dijalankan mingguan):

```bash
systemctl status fstrim.timer        # harus "active (waiting)"
```

### 2.2 Laptop tetap menyala saat lid ditutup

Server Ubuntu akan suspend saat lid ditutup. Matikan perilaku itu, lalu matikan sleep sepenuhnya:

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\nHandleLidSwitchDocked=ignore\n' \
  | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo systemctl restart systemd-logind

# Pastikan pengaturannya sudah aktif
# Kalau hasilnya s "ignore", berarti sudah aktif
# Kalau hasilnya s "suspend", jalankan "sudo systemctl restart systemd-logind" lalu cek ulang
busctl get-property org.freedesktop.login1 /org/freedesktop/login1 \
  org.freedesktop.login1.Manager HandleLidSwitch

sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

#### Matikan layar console saat tidak dipakai

Secara default, layar laptop menampilkan console login terus-menerus. Itu membuang daya dan memperpendek umur panel. Parameter kernel `consoleblank=60` mematikan layar setelah 60 detik tanpa input keyboard. Server tetap berjalan normal, dan SSH serta container tidak terpengaruh.

Parameter ditambahkan lewat drop-in di `/etc/default/grub.d/`, bukan dengan mengedit `/etc/default/grub`. Alasannya sama dengan `lid.conf`: file milik paket tetap utuh, dan semua perubahan buatan sendiri terkumpul di satu tempat.

1. Cek kondisi sekarang:

   ```bash
   grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
   ls /etc/default/grub.d/
   ```

2. Buat drop-in:

   ```bash
   echo 'GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT consoleblank=60"' \
     | sudo tee /etc/default/grub.d/90-consoleblank.cfg
   ```

   Tanda kutip tunggal di luar itu wajib. `$GRUB_CMDLINE_LINUX_DEFAULT` harus tersimpan apa adanya di file, bukan diisi oleh shell saat perintah dijalankan. Dengan begitu, nilai yang sudah ada di `/etc/default/grub` (misalnya `quiet splash` atau string kosong) dipertahankan, dan `consoleblank=60` hanya ditambahkan di belakangnya.

   Prefix `90-` membuat file ini dibaca setelah file lain di `grub.d/`, jadi parameter ini menumpuk di atas nilai yang mungkin sudah diset file lain, bukan menimpanya.

3. Buat ulang config GRUB dan pastikan parameternya masuk:

   ```bash
   sudo update-grub
   sudo grep -m1 consoleblank /boot/grub/grub.cfg
   ```

   `grub.cfg` hanya bisa dibaca root (bisa berisi hash password GRUB), jadi `grep` perlu `sudo`. Hasilnya kira-kira:

   ```text
   linux   /boot/vmlinuz-7.0.0-34-generic root=UUID=... ro  consoleblank=60
   ```

   Jika `consoleblank=60` tidak muncul, cek isi drop-in dengan `cat /etc/default/grub.d/90-consoleblank.cfg` dan lihat pesan error dari `sudo update-grub`.

4. Reboot, lalu verifikasi. Ini parameter kernel, jadi baru berlaku setelah reboot. Langkah ini bisa digabung dengan reboot di [§3.1](#31-update-timezone-paket-dasar).

   ```bash
   sudo reboot
   # setelah server menyala lagi:
   cat /proc/cmdline                                # harus mengandung consoleblank=60
   cat /sys/module/kernel/parameters/consoleblank   # harus 60
   ```

   `/proc/cmdline` adalah parameter yang benar-benar dipakai kernel yang sedang berjalan, jadi ini verifikasi akhir yang paling bisa dipercaya.

   Tes langsung: biarkan laptop tanpa input keyboard selama satu menit. Layar akan mati, dan menyala lagi begitu ada tombol yang ditekan.

Untuk membatalkan, hapus drop-in lalu buat ulang config:

```bash
sudo rm /etc/default/grub.d/90-consoleblank.cfg && sudo update-grub
```

### 2.3 Baterai

Baterai yang terus terisi 100% selama 24 jam akan cepat aus dan bisa menggembung. Banyak laptop ASUS mendukung batas pengisian lewat driver `asus-wmi`. Cek apakah X441MA termasuk:

```bash
ls /sys/class/power_supply/BAT*/charge_control_end_threshold
```

- **Jika muncul path** seperti `/sys/class/power_supply/BAT0/charge_control_end_threshold`, laptop mendukung batas pengisian. Lanjutkan ke langkah di bawah.
- **Jika muncul `No such file or directory`**, lewati langkah di bawah dan baca paragraf terakhir bagian ini.

Nilai di `/sys` hilang setiap reboot, jadi batas pengisian harus ditulis ulang setiap boot. Tugas itu dijalankan oleh sebuah systemd service.

**Langkah 1.** Buat file service di `/etc/systemd/system/battery-charge-limit.service`. Jalankan seluruh blok ini sekaligus di terminal server:

```bash
sudo tee /etc/systemd/system/battery-charge-limit.service > /dev/null <<'EOF'
[Unit]
Description=Limit battery charge to 60%

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'for f in /sys/class/power_supply/BAT*/charge_control_end_threshold; do echo 60 > "$f"; done'

[Install]
WantedBy=multi-user.target
EOF
```

Semua baris di antara `<<'EOF'` dan `EOF` menjadi isi file. Kutip tunggal pada `'EOF'` membuat `$f` tersimpan apa adanya, bukan diisi oleh shell saat perintah dijalankan.

> **Penting:** baris `EOF` penutup harus berada di kolom paling kiri, tanpa spasi sebelum atau sesudahnya. Jika terminal menampilkan prompt `>` dan tidak kembali, berarti shell belum menemukan `EOF` yang tepat. Tekan `Ctrl+C` (file tidak akan ditulis), lalu salin ulang blok di atas tanpa spasi di awal baris.

2. Pastikan isi file benar:

   ```bash
   cat /etc/systemd/system/battery-charge-limit.service
   ```

3. Daftarkan service, aktifkan saat boot, dan jalankan sekarang:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now battery-charge-limit.service
   ```

4. Verifikasi:

   ```bash
   systemctl status battery-charge-limit.service --no-pager      # "status=0/SUCCESS"
   cat /sys/class/power_supply/BAT*/charge_control_end_threshold  # harus 60
   ```

   Firmware lama kadang menerima nilai tapi mengabaikannya. Tes setelah charger tersambung beberapa jam: jika persentase baterai tertahan di sekitar 60%, batasnya bekerja.

   ```bash
   cat /sys/class/power_supply/BAT*/capacity                     # persentase saat ini
   cat /sys/class/power_supply/BAT*/status                       # "Not charging" saat batas tercapai
   ```

Jika baterai sedang di atas 60%, baterai tidak akan dikuras sampai 60%. Baterai hanya berhenti diisi, lalu turun perlahan ke batas itu.

Jika file itu tidak ada, berarti firmware tidak mendukung batas pengisian. Periksa fisik laptop secara berkala: casing yang terangkat atau touchpad yang menonjol adalah tanda baterai menggembung, dan laptop harus segera dimatikan.

Saat listrik padam, baterai menjaga server tetap hidup. Jika padamnya lebih lama dari daya tahan baterai, sebaiknya server mati dengan bersih daripada mati mendadak. Pasang `upower` dan atur agar laptop mati ketika baterai kritis:

```bash
sudo apt install -y upower
sudo sed -i \
  -e 's/^UsePercentageForPolicy=.*/UsePercentageForPolicy=true/' \
  -e 's/^PercentageAction=.*/PercentageAction=5/' \
  -e 's/^CriticalPowerAction=.*/CriticalPowerAction=PowerOff/' \
  /etc/UPower/UPower.conf
sudo systemctl restart upower
upower -i "$(upower -e | grep -m1 BAT)"                          # status baterai
```

Laptop umumnya **tidak** punya opsi BIOS *Restore on AC Power Loss*. Jika baterai sampai habis, server harus dinyalakan manual dengan tombol power setelah listrik kembali. Monitor uptime di [§12](#12-monitoring-dan-perawatan) yang akan memberi tahu Anda saat hal ini terjadi.

### 2.4 Jaringan

- **Kabel Ethernet, bukan Wi-Fi.** Pakai port Ethernet laptop jika ada, atau adapter USB-Ethernet. Wi-Fi di server rentan putus dan lebih lambat pulih.
- **IP tetap di LAN**: buat *DHCP reservation* di router untuk MAC address interface yang sedang dipakai server (lihat dengan `ip link`, baris `link/ether`). Saat ini `fairy-vearth` memakai Wi-Fi `wlo1` di `192.168.1.4`. Jika nanti pindah ke Ethernet, buat reservation baru untuk MAC adapter Ethernet. Cara ini lebih rapi daripada IP statis di netplan karena router tetap menjadi satu-satunya sumber kebenaran.

Interface yang aktif dan subnet LAN bisa dilihat dengan:

```bash
ip -4 route show scope link    # contoh: 192.168.1.0/24 dev wlo1 ... src 192.168.1.4
```

#### Matikan power save Wi-Fi (jika memakai Wi-Fi)

Saat power save aktif, kartu Wi-Fi tidur di antara sinyal dari router dan menyimpan paket masuk untuk diambil belakangan. Untuk server, akibatnya setiap request tertunda puluhan sampai ratusan milidetik, SSH terasa lambat, dan koneksi yang lama diam, seperti tunnel cloudflared, lebih mudah terputus.

Cek statusnya:

```bash
iw dev wlo1 get power_save     # "Power save: on" berarti aktif
```

Langkah berikut berbeda tergantung siapa yang mengelola jaringan. Cek dulu:

```bash
systemctl is-active NetworkManager systemd-networkd
```

Di `fairy-vearth` hasilnya `inactive` dan `active`, yaitu systemd-networkd (bawaan Ubuntu Server). networkd hanya mengurus IP dan routing, sedangkan koneksi Wi-Fi ditangani `wpa_supplicant` lewat netplan. Keduanya tidak punya pengaturan power save, jadi power save dimatikan langsung dengan `iw` lewat sebuah systemd service.

**Langkah 1.** Matikan untuk sesi saat ini:

```bash
sudo iw dev wlo1 set power_save off
iw dev wlo1 get power_save     # harus: Power save: off
```

**Langkah 2.** Buat service agar tetap mati setelah reboot. Salin seluruh blok sekaligus:

```bash
sudo tee /etc/systemd/system/wifi-powersave-off.service > /dev/null <<'EOF'
[Unit]
Description=Disable Wi-Fi power saving on wlo1
After=network-online.target sys-subsystem-net-devices-wlo1.device
Wants=network-online.target
BindsTo=sys-subsystem-net-devices-wlo1.device

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/iw dev wlo1 set power_save off

[Install]
WantedBy=multi-user.target
EOF
```

> Baris `EOF` penutup harus berada di kolom paling kiri. Jika terminal menampilkan prompt `>` dan tidak kembali, tekan `Ctrl+C`, lalu salin ulang tanpa spasi di awal baris.

- `BindsTo=...wlo1.device` membuat service berhenti jika interface Wi-Fi hilang, dan jalan lagi saat interface itu muncul kembali.
- `RemainAfterExit=yes` membuat status service tampil `active (exited)` setelah perintahnya selesai.

**Langkah 3.** Aktifkan dan verifikasi:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wifi-powersave-off.service
systemctl status wifi-powersave-off.service --no-pager    # active (exited), status=0/SUCCESS
```

Jika status gagal dengan pesan `No such file`, cek lokasi `iw` dengan `command -v iw` dan sesuaikan path di `ExecStart`.

**Langkah 4.** Setelah reboot berikutnya, pastikan tetap mati:

```bash
iw dev wlo1 get power_save     # harus tetap: Power save: off
```

Jika yang `active` adalah **NetworkManager**, service di atas tidak diperlukan. NetworkManager punya pengaturannya sendiri, dengan nilai `2` berarti power save dimatikan:

```bash
printf '[connection]\nwifi.powersave = 2\n' \
  | sudo tee /etc/NetworkManager/conf.d/wifi-powersave-off.conf
sudo systemctl restart NetworkManager     # Wi-Fi putus beberapa detik; SSH mungkin perlu login ulang
```

Jika server sudah pindah ke Ethernet, bagian ini tidak diperlukan. Nonaktifkan service-nya dengan `sudo systemctl disable --now wifi-powersave-off.service`.

### 2.5 Penempatan fisik

Laptop dirancang untuk dipakai sesekali, bukan menyala terus. Taruh di permukaan keras dan rata, jangan di kasur atau di dalam lemari tertutup, dan pastikan lubang ventilasi tidak terhalang. Pantau suhu sesekali:

```bash
cat /sys/class/thermal/thermal_zone*/temp     # dalam mili-derajat Celsius; 50000 = 50 °C
```

### 2.6 Swap terkompresi (zram)

zram membuat swap di dalam RAM dalam bentuk terkompresi. Halaman memori yang jarang dipakai dikompresi dua sampai tiga kali, jadi RAM 3,3 GiB terasa lebih lega tanpa menulis ke SSD:

```bash
sudo apt install -y systemd-zram-generator
printf '[zram0]\nzram-size = ram / 2\ncompression-algorithm = zstd\nswap-priority = 100\n' \
  | sudo tee /etc/systemd/zram-generator.conf
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0.service
swapon --show                                  # zram0 harus muncul dengan PRIO 100
```

Swap 7,6 GiB di disk yang dibuat installer tetap dibiarkan sebagai cadangan terakhir. Prioritasnya lebih rendah (biasanya `-2`), jadi kernel mengisi zram lebih dulu dan baru menyentuh SSD saat zram penuh. Jika `swapon --show` menunjukkan swap disk mulai sering terpakai, itu tanda aplikasi sudah melebihi anggaran di [§2.1](#21-resource-dan-anggaran-memori). Solusinya mengurangi beban, bukan menambah swap.

---

## 3. Base OS dan hardening

### 3.1 Update, timezone, paket dasar

```bash
sudo apt update && sudo apt full-upgrade -y
sudo timedatectl set-timezone Asia/Jakarta
sudo apt install -y curl ca-certificates gnupg rsync ufw unattended-upgrades htop ncdu
sudo reboot
```

Hostname `fairy-vearth` sudah diatur saat instalasi. Pastikan `/etc/hosts` mencatat nama yang sama. Jika tidak, `sudo` akan menampilkan peringatan `unable to resolve host`:

```bash
grep fairy-vearth /etc/hosts || echo '127.0.1.1 fairy-vearth' | sudo tee -a /etc/hosts
```

### 3.2 Update keamanan otomatis

```bash
sudo dpkg-reconfigure -plow unattended-upgrades     # pilih "Yes"
```

Izinkan reboot otomatis di jam sepi, setelah backup malam (lihat [§11](#11-backup)) selesai:

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local <<'EOF'
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
EOF
```

Semua container memakai `restart: unless-stopped` dan Docker serta cloudflared aktif saat boot, jadi semua project kembali hidup sendiri setelah reboot.

Paket dari repo Docker dan Cloudflare tidak termasuk *allowed origins* bawaan, jadi keduanya tidak di-upgrade otomatis. Itu disengaja: upgrade Docker sebaiknya dilakukan sambil diawasi.

### 3.3 SSH: hanya key, tanpa root

Dari laptop, salin public key ke server (masih memakai password untuk terakhir kalinya):

```bash
ssh-copy-id <admin>@<ip-lan-server>
```

Lalu di server:

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers <admin> deploy
EOF

sudo sshd -t && sudo systemctl restart ssh
```

> **Jangan tutup sesi SSH yang sedang aktif.** Buka terminal baru dan pastikan login dengan key berhasil sebelum keluar.

File dinamai `10-...` dengan sengaja. sshd memakai nilai **pertama** yang ditemukan, dan instalasi Ubuntu kadang membuat `50-cloud-init.conf` berisi `PasswordAuthentication yes`. Prefix angka kecil memastikan hardening menang. Cek nilai efektifnya:

```bash
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin'
```

### 3.4 Firewall

Tunnel hanya membutuhkan koneksi keluar, jadi semua koneksi masuk bisa ditolak kecuali SSH dari LAN:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp   # sesuaikan subnet LAN
sudo ufw enable
sudo ufw status verbose
```

Fail2ban tidak diperlukan: SSH tidak terjangkau dari internet, hanya dari LAN, Tailscale, dan tunnel yang dijaga Cloudflare Access.

> **Docker mengabaikan UFW.** Port yang dipublikasikan dengan `ports: "3000:3000"` langsung terbuka ke jaringan, melewati aturan UFW, karena Docker menulis aturan iptables sendiri. Karena itu seluruh guide ini selalu menulis `127.0.0.1:` di depan port, atau tidak mempublikasikan port sama sekali.

### 3.5 Akses admin dari luar rumah (opsional, direkomendasikan)

[Tailscale](https://tailscale.com) memberi akses SSH ke server dari mana saja tanpa membuka port:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
sudo ufw allow in on tailscale0
```

Setelah itu `ssh <admin>@fairy-vearth` jalan dari laptop yang terhubung ke tailnet yang sama. Di admin console Tailscale, matikan *key expiry* untuk device server agar tidak terputus setiap 180 hari.

#### Verifikasi Tailscale

Jalankan setelah instalasi, atau jika Tailscale sudah pernah di-setup sebelumnya dan Anda ingin memastikan kondisinya.

**1. Terpasang dan daemon berjalan.** Di server:

```bash
tailscale version
systemctl is-active tailscaled         # harus: active
systemctl is-enabled tailscaled        # harus: enabled (jalan otomatis saat boot)
```

`command not found` berarti Tailscale belum terpasang. Ulangi instalasi di atas.

**2. Sudah login ke tailnet.** Di server:

```bash
tailscale status
tailscale ip -4                        # IP Tailscale server, 100.x.y.z
```

- Baris pertama `tailscale status` adalah server ini, dan namanya harus `fairy-vearth`. Jika tertulis nama lain, kemungkinan Tailscale di-setup sebelum hostname diganti. Ubah nama device di [admin console](https://login.tailscale.com/admin/machines).
- `Logged out` atau `NeedsLogin` berarti server belum login. Jalankan `sudo tailscale up`, lalu buka URL login yang dicetak.

**3. Key expiry dimatikan.** Di server:

```bash
tailscale status --json | grep -i keyexpiry
```

- **Tidak ada output** berarti expiry sudah dimatikan. Ini yang diinginkan.
- **Ada tanggal** berarti server akan terputus dari tailnet pada tanggal itu. Buka [admin console](https://login.tailscale.com/admin/machines), klik `⋯` di `fairy-vearth`, lalu pilih **Disable key expiry**.

Secara default setiap perangkat Tailscale harus login ulang setiap 180 hari. Untuk laptop itu wajar, tapi server tidak punya orang di depannya untuk login ulang, jadi akses jarak jauh baru terputus berbulan-bulan kemudian, biasanya saat Anda sedang tidak di rumah.

**4. Firewall mengizinkan Tailscale.** Di server:

```bash
sudo ufw status | grep tailscale0
```

Jika tidak ada output, tambahkan aturannya dengan `sudo ufw allow in on tailscale0`.

Paket Tailscale masuk lewat interface `tailscale0` dengan IP di range `100.64.0.0/10`, bukan lewat subnet LAN `192.168.1.0/24`. Tanpa aturan ini, SSH lewat Tailscale diblokir walaupun `tailscale status` terlihat normal.

**5. Tes SSH dari Mac.** Mac harus login ke tailnet yang sama. Cek dengan `tailscale status` di Mac atau ikon Tailscale di menu bar.

```bash
ssh <admin>@fairy-vearth               # lewat MagicDNS
ssh <admin>@100.x.y.z                  # lewat IP dari langkah 2
```

Untuk membuktikan akses dari luar rumah benar-benar berfungsi, putuskan Mac dari Wi-Fi rumah, sambungkan ke hotspot HP, lalu ulangi perintah di atas.

#### Jika muncul `REMOTE HOST IDENTIFICATION HAS CHANGED`

Peringatan ini biasanya muncul saat SSH lewat nama `fairy-vearth` gagal, sementara SSH lewat IP berhasil. Penyebab yang paling umum: Mac masih menyimpan host key lama untuk nama itu di `~/.ssh/known_hosts`, misalnya dari sebelum Ubuntu diinstal ulang. Instalasi baru membuat host key baru.

`known_hosts` mencatat key per nama, bukan per mesin. `fairy-vearth`, `192.168.1.4`, dan `100.x.y.z` adalah tiga entri terpisah, jadi satu jalur bisa gagal sementara jalur lain berhasil.

Jangan langsung menghapus entrinya. Peringatan ini memang dibuat untuk menangkap mesin lain yang menyamar sebagai server Anda.

1. **Cocokkan fingerprint.** Jalankan di server, lewat SSH dengan IP atau langsung di layar laptop:

   ```bash
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```

   Hasilnya harus sama persis dengan fingerprint `SHA256:...` di pesan peringatan. Jika berbeda, **berhenti**: ada perangkat lain yang menjawab nama `fairy-vearth`.

2. **Hapus entri lama di Mac**, hanya jika fingerprint sama:

   ```bash
   ssh-keygen -R fairy-vearth
   ```

   Perintah ini menghapus semua entri untuk nama itu, termasuk yang tersimpan dalam bentuk hash, dan membuat cadangan di `~/.ssh/known_hosts.old`.

3. **Sambung ulang** dengan `ssh <admin>@fairy-vearth`. Saat ditanya `Are you sure you want to continue connecting?`, pastikan fingerprint-nya sama dengan langkah 1, lalu jawab `yes`.

### 3.6 Batasi ukuran log sistem

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=500M\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
sudo systemctl restart systemd-journald
```

---

## 4. Docker

Pakai repo resmi Docker, bukan paket `docker.io` dari Ubuntu, supaya mendapat Compose plugin terbaru:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Batasi log container dan biarkan container tetap jalan saat daemon Docker di-restart atau di-upgrade:

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true
}
EOF

sudo systemctl enable --now docker
sudo systemctl restart docker
sudo docker run --rm hello-world
```

Tanpa batas log, container yang cerewet bisa memenuhi disk dalam hitungan minggu.

### 4.1 Izinkan user admin memakai Docker tanpa sudo

Perintah `docker` dan `docker compose` di bagian selanjutnya ditulis tanpa `sudo`. Agar bisa begitu, user admin harus masuk grup `docker`. Tanpa grup ini, perintah Docker gagal dengan:

```text
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

**Langkah 1.** Tambahkan user ke grup `docker`:

```bash
sudo usermod -aG docker <admin>
id -nG <admin>                 # catatan sistem: "docker" harus sudah ada
```

**Langkah 2.** Login ulang. Daftar grup sebuah shell ditetapkan saat login, jadi sesi yang sedang berjalan belum mengenal grup baru. `groups` di sesi lama masih tidak menampilkan `docker`, dan itu normal.

```bash
exit                           # keluar dari SSH
ssh <admin>@fairy-vearth       # login lagi
```

Sesi tmux atau screen yang sudah terbuka juga perlu dibuat ulang. Jika Mac memakai SSH multiplexing (`ControlMaster` di `~/.ssh/config`), tutup semua terminal yang tersambung ke server sebelum SSH lagi, karena sesi baru bisa memakai ulang koneksi lama.

Untuk sementara, `newgrp docker` membuka shell baru yang langsung punya grup tersebut, tapi hanya berlaku di terminal itu.

**Langkah 3.** Verifikasi:

```bash
groups                         # sekarang ada "docker"
docker ps                      # tanpa error permission
```

Ingat bahwa grup `docker` **setara root**: anggotanya bisa menjalankan container yang me-mount `/` milik host dan mengubah file apa pun. Untuk user admin yang memang sudah punya `sudo`, ini tidak menambah risiko. User `deploy` sengaja **tidak** dimasukkan ke grup ini. Ia hanya bisa menjalankan satu script lewat `sudo` (lihat [§9.3](#93-script-redeploy)).

Installer Ubuntu juga memasukkan user admin ke grup `lxd`, yang sama-sama setara root. Guide ini tidak memakai LXD, jadi grup itu boleh dilepas agar hak akses lebih rapi (opsional):

```bash
sudo gpasswd -d <admin> lxd
```

---

## 5. Struktur direktori dan network

```text
/opt/stack/
├── edge/                       # Caddy, satu untuk semua project
│   ├── compose.yaml
│   └── caddy/
│       ├── Caddyfile           # global + snippet + fallback
│       └── sites/
│           ├── indraarianggi.xyz.caddy
│           └── todo.caddy
├── postgres/                   # database bersama
│   ├── compose.yaml
│   └── pg_password.txt
└── apps/
    └── todo/                   # satu folder per aplikasi dinamis
        ├── compose.yaml
        ├── .env
        └── data/               # file persisten aplikasi (upload, dsb.)

/srv/
└── indraarianggi.xyz/site/     # hasil build situs statis (diisi oleh CI)
```

Aturannya: config dan data penting di `/opt/stack` (di-backup), hasil build di `/srv` (tidak di-backup, karena CI bisa membuatnya ulang kapan saja).

Buat semua folder sekaligus, dimiliki user admin, supaya config bisa diedit tanpa `sudo`:

```bash
sudo install -d -m 0755 -o <admin> -g <admin> \
  /opt/stack \
  /opt/stack/edge \
  /opt/stack/edge/caddy \
  /opt/stack/edge/caddy/sites \
  /opt/stack/postgres \
  /opt/stack/apps
ls -ld /opt/stack /opt/stack/*/ /opt/stack/edge/caddy /opt/stack/edge/caddy/sites   # semua milik <admin>
```

`install -d` membuat folder sekaligus mengatur permission (`-m`) dan pemilik (`-o`, `-g`). Pemilik dan permission itu **hanya** diterapkan ke folder yang disebut eksplisit. Folder perantara yang ikut dibuat otomatis akan dimiliki root. Karena itu setiap tingkat ditulis satu per satu.

Network Docker:

```bash
sudo docker network create edge
sudo docker network create --internal db
```

- `edge`: Caddy dan semua aplikasi web bergabung di sini. Caddy menjangkau aplikasi lewat nama container, jadi aplikasi tidak perlu mempublikasikan port apa pun.
- `db`: hanya aplikasi yang butuh database dan Postgres. `--internal` berarti network ini tidak punya jalur ke internet, jadi Postgres tidak bisa menghubungi dunia luar.

---

## 6. Edge proxy: satu Caddy untuk semua project

### 6.1 Compose

`/opt/stack/edge/compose.yaml`:

```yaml
name: edge

services:
  caddy:
    image: caddy:2-alpine
    container_name: edge-caddy
    restart: unless-stopped
    # Loopback saja: cloudflared menjangkau ini, LAN dan internet tidak.
    ports:
      - '127.0.0.1:8080:80'
    volumes:
      # Mount folder, bukan file tunggal: editor yang menyimpan file dengan
      # mengganti inode membuat bind mount file tunggal menunjuk file lama.
      - ./caddy:/etc/caddy:ro
      # Path di dalam container sama dengan di host, supaya Caddyfile mudah dibaca.
      - /srv:/srv:ro
      - caddy-data:/data
      - caddy-config:/config
    networks: [edge]
    mem_limit: 128m
    security_opt:
      - no-new-privileges:true
    cap_drop: [ALL]
    cap_add: [NET_BIND_SERVICE]

networks:
  edge:
    external: true

volumes:
  caddy-data:
  caddy-config:
```

### 6.2 Caddyfile utama

`/opt/stack/edge/caddy/Caddyfile`:

```caddyfile
# TLS berhenti di edge Cloudflare, dan hanya cloudflared yang menjangkau Caddy
# lewat loopback, jadi Caddy cukup bicara HTTP biasa.
{
	auto_https off
	servers {
		# Request datang dari cloudflared lewat gateway Docker (range privat).
		# Percayai header Cloudflare agar log mencatat IP pengunjung asli.
		trusted_proxies static private_ranges
		client_ip_headers CF-Connecting-IP
	}
}

(common) {
	encode zstd gzip
	log {
		output stdout
	}
	header {
		X-Content-Type-Options nosniff
		Referrer-Policy strict-origin-when-cross-origin
		-Server
	}
}

# Situs statis. Argumen: direktori root.
# Membutuhkan 404.html di root situs.
(static) {
	import common
	root * {args[0]}
	file_server
	handle_errors {
		rewrite * /404.html
		file_server
	}
}

# Cache untuk output Astro: aset ber-hash di /_astro boleh immutable,
# sisanya (HTML, feed, sitemap) wajib revalidate setiap deploy.
(astro_cache) {
	@hashed path /_astro/*
	@revalidate not path /_astro/*
	header @hashed Cache-Control "public, max-age=31536000, immutable"
	header @revalidate Cache-Control "public, max-age=0, must-revalidate"
}

# Aplikasi dinamis. Argumen: upstream (nama-container:port).
(app) {
	import common
	reverse_proxy {args[0]}
}

import sites/*.caddy

# Fallback: subdomain yang belum dipakai mendapat 404, bukan situs lain.
:80 {
	respond "Not found" 404
}
```

Setiap site memakai prefix `http://`. Dengan `auto_https off`, alamat tanpa skema tetap diasumsikan HTTPS di port 443, padahal Caddy ini hanya mendengarkan port 80.

`admin off` sengaja tidak dipakai. Admin API Caddy hanya mendengarkan `localhost` di dalam container, jadi tidak terekspos, dan API itulah yang membuat reload tanpa downtime bisa dilakukan.

### 6.3 Menjalankan dan me-reload

```bash
cd /opt/stack/edge
docker compose up -d

# Setiap kali mengubah file di caddy/:
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

`reload` mengganti config tanpa memutus koneksi yang sedang berjalan. Jika config baru tidak valid, Caddy menolaknya dan tetap memakai config lama.

---

## 7. Cloudflare: domain dan Tunnel

### 7.1 Pindahkan DNS ke Cloudflare

1. Buat akun Cloudflare, *Add a domain*, masukkan `indraarianggi.xyz`, pilih plan **Free**.
2. Cloudflare memberikan dua nameserver. Ganti nameserver di registrar domain `.xyz` dengan dua nilai itu.
3. Tunggu status domain menjadi **Active** (biasanya beberapa menit sampai beberapa jam).
4. Hapus record A/AAAA bawaan yang mengarah ke parking page registrar, jika ada.

Pengaturan yang disarankan di dashboard:

| Menu | Pengaturan |
|---|---|
| SSL/TLS, Edge Certificates | **Always Use HTTPS**: on. **Minimum TLS Version**: 1.2 |
| SSL/TLS, Edge Certificates | **HSTS**: aktifkan *setelah* semua subdomain terbukti jalan di HTTPS. Mulai dengan `max-age` pendek (misalnya 1 bulan) |
| Security, Bots | **Bot Fight Mode**: on (opsional) |

Universal SSL gratis dari Cloudflare mencakup `indraarianggi.xyz` dan `*.indraarianggi.xyz` (satu level). Subdomain bertingkat seperti `api.todo.indraarianggi.xyz` **tidak** tercakup, jadi pakai pola `todo-api.indraarianggi.xyz`.

### 7.2 Install cloudflared

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt update && sudo apt install -y cloudflared
```

### 7.3 Buat tunnel dan record DNS

```bash
cloudflared tunnel login                        # buka URL yang dicetak, pilih indraarianggi.xyz
cloudflared tunnel create fairy-vearth          # mencetak UUID tunnel
cloudflared tunnel route dns fairy-vearth indraarianggi.xyz
cloudflared tunnel route dns fairy-vearth www.indraarianggi.xyz
cloudflared tunnel route dns fairy-vearth '*.indraarianggi.xyz'
cloudflared tunnel route dns fairy-vearth ssh.indraarianggi.xyz
```

Jika perintah wildcard ditolak, buat record secara manual di dashboard DNS: type `CNAME`, name `*`, target `<UUID>.cfargotunnel.com`, proxy status **Proxied**.

Record eksplisit (`www`, `ssh`) selalu didahulukan di atas wildcard, jadi keduanya aman berdampingan.

### 7.4 Config tunnel

`/etc/cloudflared/config.yml`:

```yaml
tunnel: <UUID> # 4293d549-c29f-4a34-8170-81346f63481c
credentials-file: /etc/cloudflared/credentials.json

ingress:
  # Jalur deploy CI. Dijaga Cloudflare Access (service token), lalu SSH key.
  - hostname: ssh.indraarianggi.xyz
    service: ssh://localhost:22

  # Semua traffic web ke satu Caddy; Caddy yang memilih situs berdasarkan Host.
  - hostname: indraarianggi.xyz
    service: http://localhost:8080
  - hostname: '*.indraarianggi.xyz'
    service: http://localhost:8080

  # Wajib: catch-all untuk hostname yang tidak cocok.
  - service: http_status:404
```

Urutan penting: cloudflared mencocokkan aturan dari atas, jadi `ssh.` harus berada sebelum wildcard.

```bash
sudo install -d -m 0755 /etc/cloudflared
sudo install -m 0600 ~/.cloudflared/<UUID>.json /etc/cloudflared/credentials.json
# tulis config.yml di atas ke /etc/cloudflared/config.yml

cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://todo.indraarianggi.xyz
sudo cloudflared --config /etc/cloudflared/config.yml service install
sudo systemctl enable --now cloudflared
cloudflared tunnel info fairy-vearth            # harus ada koneksi aktif
```

Perintah `ingress rule` menunjukkan aturan mana yang cocok untuk sebuah URL, berguna untuk mengecek urutan.

Setelah ini, menambah subdomain baru **tidak** pernah membutuhkan perubahan di Cloudflare maupun cloudflared. Cukup tambah blok di Caddy.

### 7.5 Jalur deploy `ssh.indraarianggi.xyz` dan Cloudflare Access

#### Untuk apa hostname ini

`ssh.indraarianggi.xyz` adalah **jalur khusus bagi GitHub Actions untuk mengirim hasil build ke server**. Jalur ini tidak untuk pengunjung, dan tidak untuk login Anda sehari-hari.

Saat Anda push ke `main`, website di-build di server GitHub, bukan di `fairy-vearth`. Hasilnya (`dist/`) harus dikirim ke `/srv/indraarianggi.xyz/site`. Tapi server tidak membuka port apa pun ke internet, router tidak meneruskan port 22, dan server bisa saja berada di belakang CGNAT. Jadi GitHub tidak punya jalan untuk menghubungi server secara langsung.

Satu-satunya jalur masuk dari internet adalah Cloudflare Tunnel, koneksi yang dibuka dari dalam server ke Cloudflare. Aturan `ssh.indraarianggi.xyz` di [§7.4](#74-config-tunnel) adalah "pintu" di tunnel itu yang diteruskan ke sshd (`localhost:22`), bukan ke Caddy.

```text
push ke main
   ↓
GitHub Actions: pnpm test, pnpm build → dist/
   ↓
rsync via SSH ke ssh.indraarianggi.xyz
   ↓
Cloudflare: cek service token        ← kunci 1
   ↓  (lewat tunnel)
cloudflared di fairy-vearth → sshd (localhost:22)
   ↓
sshd: cek SSH key milik user deploy   ← kunci 2
   ↓
rrsync: hanya boleh menulis ke /srv/indraarianggi.xyz/site
   ↓
Caddy langsung menyajikan file baru
```

#### Kenapa aman walaupun SSH terjangkau dari internet

| Lapisan | Siapa yang lolos |
|---|---|
| **Cloudflare Access** (langkah di bawah) | Hanya pemegang *service token*, yang disimpan sebagai secret di GitHub. Orang lain sudah ditolak di Cloudflare sebelum satu paket pun sampai ke server |
| **SSH key user `deploy`** ([§8](#8-pola-a-situs-statis-website-ini)) | Hanya pemegang private key, yang juga disimpan sebagai secret di GitHub |
| **Forced command** (`rrsync -wo` atau `redeploy`) | Kalaupun kedua kunci bocor, key itu hanya bisa menulis ke satu folder situs atau me-redeploy satu aplikasi. Tidak bisa membuka shell atau menjalankan perintah lain |

#### Jalur mesin vs jalur admin

| Hostname | Dipakai oleh | Lewat |
|---|---|---|
| `ssh.indraarianggi.xyz` | Mesin (GitHub Actions) | Cloudflare Tunnel + Access |
| `fairy-vearth` / `192.168.1.4` | Anda (admin) | Tailscale ([§3.5](#35-akses-admin-dari-luar-rumah-opsional-direkomendasikan)) atau LAN |

Jangan memakai `ssh.indraarianggi.xyz` untuk login sehari-hari. Jalur itu dikunci khusus untuk deploy.

Server juga tidak menjalankan GitHub runner sendiri (*self-hosted runner*), walaupun cara itu menghapus kebutuhan jalur ini. Repo ini publik, jadi siapa pun bisa membuat pull request berisi kode berbahaya, dan self-hosted runner akan menjalankannya di server. Dengan pola "build di GitHub, kirim lewat jalur yang dikunci", kode dari luar tidak pernah dijalankan di `fairy-vearth`.

#### Kapan mulai berfungsi

Aturan ingress `ssh.indraarianggi.xyz` boleh dipasang sejak awal, tapi baru bisa dipakai setelah tiga hal siap:

1. Access application dan service token (langkah di bawah).
2. User `deploy` dan key-nya ([§8](#8-pola-a-situs-statis-website-ini)).
3. Secrets di repository GitHub (`deploy/README.md` langkah 6).

#### Menyiapkan Cloudflare Access

Ini adalah versi rinci langkah 3 di `deploy/README.md`. Nama menu di dashboard Cloudflare sering berubah. Nama di bawah mengikuti dokumentasi Cloudflare per 2026, jadi jika ada yang sedikit berbeda, cari menu yang paling mirip.

> **Lakukan ini secepatnya setelah tunnel berjalan, idealnya sebelum `service install` di [§7.4](#74-config-tunnel).** Tanpa Access application, `ssh.indraarianggi.xyz` terbuka untuk siapa saja di internet. sshd tetap menolak login tanpa key yang benar ([§3.3](#33-ssh-hanya-key-tanpa-root)), tapi server akan menerima percobaan login dari bot. Jika tunnel sudah terlanjur berjalan, jangan tunda langkah ini.

**Langkah 0: aktifkan Zero Trust (sekali saja).**

1. Di [dash.cloudflare.com](https://dash.cloudflare.com), buka menu **Zero Trust** di sidebar.
2. Saat pertama kali dibuka, Cloudflare meminta **team name**, misalnya `indraarianggi`. Nama ini menjadi subdomain halaman login Access (`indraarianggi.cloudflareaccess.com`). Pengunjung situs tidak pernah melihatnya.
3. Pilih plan **Free** (gratis sampai 50 user). Cloudflare mungkin meminta metode pembayaran walaupun plan-nya gratis. Tagihan baru muncul jika Anda sendiri memilih plan berbayar.

**Langkah 1: buat service token.**

Service token adalah pasangan *Client ID* dan *Client Secret*, semacam username dan password untuk mesin. GitHub Actions akan menyertakannya agar Cloudflare mengizinkan koneksi ke `ssh.indraarianggi.xyz`.

1. Buka **Zero Trust**, lalu **Access controls**, **Service credentials**, **Service Tokens**.
2. Klik **Create Service Token**.
3. **Name**: `github-indraarianggi.xyz`. Satu token per repository, jadi beri nama sesuai repo. Nama ini muncul di log dan memudahkan pencabutan token satu per satu.
4. **Service Token Duration**: pilih **1 year**, lalu pasang pengingat di kalender sebulan sebelum kedaluwarsa. Pilihan *Non-expiring* lebih praktis, tapi token yang bocor akan berlaku selamanya.
5. Klik **Generate token**.
6. **Segera salin Client ID dan Client Secret** ke password manager. Client Secret **hanya ditampilkan sekali**. Jika hilang, token harus dibuat ulang.

Nanti keduanya dimasukkan ke secrets GitHub:

| Nilai | Secret GitHub |
|---|---|
| Client ID | `CF_ACCESS_CLIENT_ID` |
| Client Secret | `CF_ACCESS_CLIENT_SECRET` |

**Langkah 2: buat Access application untuk `ssh.indraarianggi.xyz`.**

1. Buka **Zero Trust**, lalu **Access controls**, **Applications**.
2. Klik **Create new application**, lalu pilih **Self-hosted and private**.
3. Klik **Add public hostname**:
   - **Subdomain**: `ssh`
   - **Domain**: `indraarianggi.xyz`
   - **Path**: kosongkan
4. **Application name**: `Deploy SSH`.

**Langkah 3: tambahkan policy *Service Auth*.**

Masih di halaman yang sama, di bagian **Access policies**, buat policy baru:

| Kolom | Nilai |
|---|---|
| **Policy name** | `GitHub Actions deploy` |
| **Action** | **Service Auth** |
| **Include**, selector | **Service Token** |
| **Include**, value | `github-indraarianggi.xyz` (token dari Langkah 1) |

Action harus **Service Auth**, bukan *Allow*. *Allow* ditujukan untuk manusia yang login lewat browser. Dengan *Allow*, Cloudflare akan menampilkan halaman login ke GitHub Actions, dan deploy macet.

Selector **Service Token** hanya mengizinkan token yang Anda pilih. Ada juga selector **Any Access Service Token** yang menerima semua token di akun. Jangan pakai itu, karena token yang dibuat untuk keperluan lain akan ikut lolos.

**Langkah 4: pengaturan lain di aplikasi yang sama.**

- **Identity providers / login methods**: biarkan default. Tidak ada policy *Allow*, jadi tidak ada manusia yang bisa lolos lewat halaman login.
- **Additional settings**: jika ada opsi **401 responses for Service Auth policies**, aktifkan. Permintaan tanpa token yang valid akan langsung mendapat `401`, bukan dialihkan ke halaman login. Hasilnya lebih jelas saat men-debug deploy yang gagal.
- Klik **Create** (atau **Save**).

**Langkah 5: verifikasi dari Mac.**

Tanpa token, Cloudflare harus menolak:

```bash
curl -sI https://ssh.indraarianggi.xyz | head -1
# HTTP/2 401          ← jika opsi 401 diaktifkan
# HTTP/2 302          ← dialihkan ke halaman login *.cloudflareaccess.com
```

Dengan token, koneksi harus tembus sampai sshd. Mac perlu `cloudflared` (`brew install cloudflared`):

```bash
export TUNNEL_SERVICE_TOKEN_ID='<Client ID>'
export TUNNEL_SERVICE_TOKEN_SECRET='<Client Secret>'
ssh -o ProxyCommand='cloudflared access ssh --hostname %h' \
  deploy@ssh.indraarianggi.xyz
unset TUNNEL_SERVICE_TOKEN_ID TUNNEL_SERVICE_TOKEN_SECRET
```

Pada koneksi pertama, SSH menampilkan fingerprint host key dan bertanya `Are you sure you want to continue connecting?`. Cocokkan dengan fingerprint server, yang dijalankan di server:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Jawab `yes` hanya jika keduanya sama. Fingerprint tersimpan di `~/.ssh/known_hosts` untuk nama `ssh.indraarianggi.xyz`, terpisah dari entri `fairy-vearth` dan IP.

Jangan menambahkan `-o BatchMode=yes` pada percobaan pertama. BatchMode tidak bisa menampilkan pertanyaan tersebut, jadi SSH langsung berhenti dengan `Host key verification failed.` Pesan itu sebenarnya menandakan koneksi sudah sampai ke sshd, karena host key hanya bisa diterima dari sshd. Hanya saja, fingerprint-nya belum tercatat di Mac.

Setelah fingerprint diterima, hasil yang **benar** sebelum user `deploy` dan key-nya disiapkan di [§8](#8-pola-a-situs-statis-website-ini) adalah:

```text
deploy@ssh.indraarianggi.xyz: Permission denied (publickey).
```

Pesan ini berasal dari sshd di `fairy-vearth`, artinya koneksi sudah melewati Cloudflare Access dan tunnel. Jika cloudflared malah membuka browser atau menampilkan error Access, berarti token atau policy-nya belum benar.

Untuk memastikan percobaan tadi sampai ke server, lihat log SSH di server:

```bash
sudo journalctl -u ssh -n 5 --no-pager
```

**Repository berikutnya.** Untuk setiap repo lain yang men-deploy ke server ini:

1. Buat service token baru dengan nama repo itu (Langkah 1).
2. Buka aplikasi `Deploy SSH`, edit policy `GitHub Actions deploy`, lalu tambahkan token baru di **Include** dengan selector **Service Token**. Beberapa nilai di Include berarti "token mana saja dari daftar ini".

Satu token per repo lebih baik daripada satu token untuk semua. Jika satu repo bocor, cukup cabut token repo itu, dan repo lain tetap bisa deploy.

**Perawatan token.** Di **Service Tokens**, menu `⋯` pada setiap token berisi:

- **Refresh**: perpanjang satu tahun. Lakukan saat pengingat kalender berbunyi.
- **Rotate secret**: buat secret baru, misalnya jika curiga bocor. Perbarui `CF_ACCESS_CLIENT_SECRET` di GitHub setelahnya.
- **Delete**: cabut token, misalnya untuk project yang sudah tidak ada.

---

## 8. Pola A: situs statis (website ini)

Untuk situs yang hasil build-nya hanya HTML, CSS, JS, dan aset: Astro, Vite SPA, Hugo, dsb.

### 8.1 User deploy

Satu user `deploy` untuk semua project. Setiap repo punya **key sendiri** yang di-*forced command* ke direktori situsnya, sehingga key repo A tidak bisa menyentuh situs B.

```bash
sudo useradd --create-home --shell /bin/bash deploy
sudo install -d -m 0700 -o deploy -g deploy /home/deploy/.ssh
sudo install -m 0600 -o deploy -g deploy /dev/null /home/deploy/.ssh/authorized_keys
```

### 8.2 Direktori situs dan key

```bash
sudo install -d -m 0755 -o deploy -g deploy /srv/indraarianggi.xyz /srv/indraarianggi.xyz/site
```

Setiap repo mendapat satu deploy key. Private key-nya disimpan sebagai secret GitHub, sedangkan public key-nya dipasang di server sebagai **satu baris** di `/home/deploy/.ssh/authorized_keys`, dengan format:

```text
command="/usr/bin/rrsync -wo /srv/indraarianggi.xyz/site",no-agent-forwarding,no-port-forwarding,no-pty,no-user-rc,no-X11-forwarding ssh-ed25519 AAAA... deploy@indraarianggi.xyz
```

Baris ini **bukan perintah** untuk dijalankan, melainkan isi file. Bagian sebelum `ssh-ed25519` adalah opsi yang membatasi key tersebut. `command=` memaksa setiap koneksi dengan key ini menjalankan `rrsync` dalam mode tulis saja (`-wo`) ke satu folder, apa pun perintah yang diminta client. Opsi `no-*` menutup fitur SSH lain seperti terminal, port forwarding, dan agent forwarding.

Langkah-langkahnya terjadi di dua tempat:

| Langkah | Di mana | Hasil |
|---|---|---|
| 1. Buat pasangan key | Mac | Private key (untuk GitHub) dan public key |
| 2. Kirim public key | Mac → server | File `.pub` di `/tmp` server |
| 3. Pasang di `authorized_keys` | Server | Key hanya boleh menjalankan `rrsync` |
| 4. Tes | Mac | Bukti key diterima tapi terbatas |
| 5. Isi secrets GitHub | Mac / browser | Workflow siap deploy |

Key dibuat di Mac, bukan di server, karena private key harus berakhir di GitHub. Server cukup menyimpan public key, yang memang aman dibagikan.

**Langkah 1.** Buat key di Mac:

```bash
ssh-keygen -t ed25519 -C deploy@indraarianggi.xyz -f ~/.ssh/deploy_indraarianggi_xyz -N ''
```

Hasilnya dua file:

- `~/.ssh/deploy_indraarianggi_xyz`: **private key**, untuk secret `DEPLOY_SSH_KEY`.
- `~/.ssh/deploy_indraarianggi_xyz.pub`: **public key**, untuk server.

`-N ''` berarti tanpa passphrase. GitHub Actions tidak bisa mengetik passphrase, dan keamanan key ini sudah dijaga oleh forced command `rrsync`.

**Langkah 2.** Kirim public key ke server, dari Mac:

```bash
scp ~/.ssh/deploy_indraarianggi_xyz.pub <admin>@fairy-vearth:/tmp/
```

**Langkah 3.** Pasang di `authorized_keys`, di server:

```bash
command -v rrsync          # harus: /usr/bin/rrsync

line="command=\"/usr/bin/rrsync -wo /srv/indraarianggi.xyz/site\",no-agent-forwarding,no-port-forwarding,no-pty,no-user-rc,no-X11-forwarding $(cat /tmp/deploy_indraarianggi_xyz.pub)"
echo "$line" | sudo tee -a /home/deploy/.ssh/authorized_keys > /dev/null
rm /tmp/deploy_indraarianggi_xyz.pub
```

Shell menyusun baris lengkap, dengan `$(cat ...)` diganti isi public key, lalu `sudo tee -a` menambahkannya di akhir file. `-a` (*append*) memastikan key lain yang sudah ada tidak terhapus.

Cek hasilnya:

```bash
sudo cat /home/deploy/.ssh/authorized_keys     # SATU baris panjang per key, diawali command="/usr/bin/rrsync
sudo ls -l /home/deploy/.ssh/authorized_keys   # -rw------- deploy deploy
```

Setiap key harus utuh dalam satu baris. Jika terpotong menjadi beberapa baris, key tidak berfungsi.

**Langkah 4.** Tes dari Mac, dengan service token dari [§7.5](#75-jalur-deploy-sshindraarianggixyz-dan-cloudflare-access):

```bash
export TUNNEL_SERVICE_TOKEN_ID='<Client ID>'
export TUNNEL_SERVICE_TOKEN_SECRET='<Client Secret>'
ssh -i ~/.ssh/deploy_indraarianggi_xyz \
  -o ProxyCommand='cloudflared access ssh --hostname %h' \
  deploy@ssh.indraarianggi.xyz true
unset TUNNEL_SERVICE_TOKEN_ID TUNNEL_SERVICE_TOKEN_SECRET
```

| Hasil | Arti |
|---|---|
| Error dari `rrsync` (menyebut `rrsync` atau *invalid command*) | **Benar.** Key diterima, tapi hanya boleh menjalankan `rrsync` |
| Prompt shell `deploy@fairy-vearth:~$` | Opsi `command=` tidak terbaca. Periksa isi `authorized_keys` |
| `Permission denied (publickey)` | Key tidak cocok. Periksa Langkah 3 |

**Langkah 5.** Isi secrets di repository GitHub (**Settings → Secrets and variables → Actions → New repository secret**):

| Secret | Isi | Cara mendapatkan |
|---|---|---|
| `DEPLOY_SSH_KEY` | Seluruh isi private key, termasuk baris `-----BEGIN ...` dan `-----END ...` | Di Mac: `cat ~/.ssh/deploy_indraarianggi_xyz` |
| `DEPLOY_KNOWN_HOSTS` | Host key server, satu baris | Di server: `ssh-keyscan -t ed25519 localhost 2>/dev/null \| sed 's/^localhost/ssh.indraarianggi.xyz/'` |
| `CF_ACCESS_CLIENT_ID` | Client ID service token | [§7.5](#75-jalur-deploy-sshindraarianggixyz-dan-cloudflare-access), Langkah 1 |
| `CF_ACCESS_CLIENT_SECRET` | Client Secret service token | [§7.5](#75-jalur-deploy-sshindraarianggixyz-dan-cloudflare-access), Langkah 1 |

`DEPLOY_KNOWN_HOSTS` diambil langsung dari server lewat `localhost`, lalu namanya diganti menjadi `ssh.indraarianggi.xyz`. Dengan begitu, fingerprint yang dipercaya GitHub tidak pernah melewati jaringan yang bisa disadap.

Setelah secrets tersimpan dan deploy pertama berhasil, hapus private key di Mac (`rm ~/.ssh/deploy_indraarianggi_xyz`). Lebih sedikit salinan berarti lebih sedikit risiko bocor. Jika suatu saat butuh lagi, buat pasangan key baru dan ganti baris di `authorized_keys`.

Workflow `.github/workflows/deploy.yml` tidak perlu diubah. Penjelasan lebih lanjut tentang workflow ada di `deploy/README.md`.

**Mencabut key.** Untuk menghentikan akses satu repo, hapus barisnya dari `authorized_keys`:

```bash
sudo sed -i '/deploy@indraarianggi.xyz$/d' /home/deploy/.ssh/authorized_keys
```

Komentar di akhir baris (`-C` pada Langkah 1) menjadi penanda, jadi beri setiap key komentar yang unik.

### 8.3 Blok Caddy

`/opt/stack/edge/caddy/sites/indraarianggi.xyz.caddy`:

```caddyfile
http://indraarianggi.xyz {
	import static /srv/indraarianggi.xyz/site
	import astro_cache
}

http://www.indraarianggi.xyz {
	redir https://indraarianggi.xyz{uri} permanent
}
```

Reload Caddy ([§6.3](#63-menjalankan-dan-me-reload)), lalu push ke `main`.

### 8.4 Situs statis lain di subdomain

Untuk project statis lain, misalnya `landing.indraarianggi.xyz`:

1. `sudo install -d -m 0755 -o deploy -g deploy /srv/landing.indraarianggi.xyz/site`
2. Tambah baris `authorized_keys` baru dengan key baru yang menunjuk ke direktori itu.
3. Buat `sites/landing.caddy` berisi `http://landing.indraarianggi.xyz { import static /srv/landing.indraarianggi.xyz/site }`.
4. Salin `deploy.yml` ke repo tersebut, ganti perintah build dan `SITE_URL`.

Untuk SPA dengan client-side routing, ganti `handle_errors` dengan fallback ke `index.html`:

```caddyfile
http://landing.indraarianggi.xyz {
	import common
	root * /srv/landing.indraarianggi.xyz/site
	try_files {path} /index.html
	file_server
}
```

---

## 9. Pola B: aplikasi dinamis (container)

Untuk aplikasi yang butuh proses berjalan: Next.js SSR, API Express/Fastify/Go/Python, dsb.

Alurnya: GitHub Actions membangun image Docker, push ke GitHub Container Registry (GHCR), lalu memanggil server lewat tunnel untuk menarik image baru dan me-restart container. Server tidak pernah membangun apa pun.

### 9.1 Kontrak aplikasi

Setiap aplikasi sebaiknya:

- Punya `Dockerfile` multi-stage yang menghasilkan image kecil dan berjalan sebagai user non-root.
- Membaca seluruh konfigurasi dari environment variable.
- Menyediakan endpoint health (misalnya `GET /health` → `200`).
- Mendengarkan di `0.0.0.0:<port>` di dalam container.

### 9.2 Compose aplikasi

`/opt/stack/apps/todo/compose.yaml`:

```yaml
name: todo

services:
  web:
    image: ghcr.io/indraarianggi/todo:main
    container_name: todo-web
    restart: unless-stopped
    env_file: .env
    # Tidak ada `ports`: Caddy menjangkau container ini lewat network edge.
    networks: [edge, db]
    volumes:
      - ./data:/app/data            # hanya jika aplikasi menyimpan file
    mem_limit: 512m                 # lihat anggaran di §2.1; total limit aplikasi ≤ 1,5 GiB
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ['CMD', 'wget', '-qO-', 'http://127.0.0.1:3000/health']
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

networks:
  edge:
    external: true
  db:
    external: true
```

```bash
chmod 600 /opt/stack/apps/todo/.env
```

Jika image di GHCR bersifat private, login sekali sebagai root dengan Personal Access Token (classic) yang hanya punya scope `read:packages`:

```bash
sudo docker login ghcr.io -u indraarianggi
```

Untuk repo portofolio yang memang publik, menjadikan package GHCR publik lebih sederhana dan tidak butuh login.

Blok Caddy, `/opt/stack/edge/caddy/sites/todo.caddy`:

```caddyfile
http://todo.indraarianggi.xyz {
	import app todo-web:3000
}
```

### 9.3 Script redeploy

`/usr/local/bin/redeploy` (owner root, mode `0755`):

```bash
#!/usr/bin/env bash
# Tarik image terbaru untuk satu aplikasi lalu restart. Dipanggil oleh GitHub
# Actions lewat forced command SSH; nama aplikasi berasal dari authorized_keys,
# bukan dari client.
set -euo pipefail

app="${1:?usage: redeploy <app>}"
[[ "$app" =~ ^[a-z0-9-]+$ ]] || { echo "invalid app name: $app" >&2; exit 2; }

dir="/opt/stack/apps/$app"
[[ -f "$dir/compose.yaml" ]] || { echo "unknown app: $app" >&2; exit 2; }

# Dua deploy untuk aplikasi yang sama tidak boleh berjalan bersamaan.
exec 9>"/run/lock/redeploy-$app.lock"
flock 9

cd "$dir"
docker compose pull
# --wait menunggu healthcheck lolos, jadi deploy yang rusak membuat job CI gagal.
docker compose up -d --remove-orphans --wait --wait-timeout 120
docker image prune -f
```

Izinkan `deploy` menjalankan script ini, dan hanya script ini, sebagai root:

```bash
echo 'deploy ALL=(root) NOPASSWD: /usr/local/bin/redeploy' | sudo tee /etc/sudoers.d/deploy
sudo chmod 0440 /etc/sudoers.d/deploy
sudo visudo -c
```

Baris `authorized_keys` untuk key repo `todo`:

```text
command="sudo /usr/local/bin/redeploy todo",no-agent-forwarding,no-port-forwarding,no-pty,no-user-rc,no-X11-forwarding ssh-ed25519 AAAA... deploy@todo
```

User `deploy` tidak punya password dan setiap key-nya terkunci ke satu forced command, jadi aturan sudo ini hanya bisa dicapai lewat dua jalur yang memang diizinkan: rrsync ke satu direktori, atau redeploy satu aplikasi.

### 9.4 Workflow GitHub Actions

`.github/workflows/deploy.yml` di repo aplikasi:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-production
  cancel-in-progress: false

env:
  IMAGE: ghcr.io/${{ github.repository }}
  DEPLOY_HOST: ssh.indraarianggi.xyz

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          platforms: linux/amd64        # ganti ke linux/arm64 jika server ARM
          tags: |
            ${{ env.IMAGE }}:main
            ${{ env.IMAGE }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Install cloudflared
        run: |
          curl -fsSL -o cloudflared.deb \
            https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
          sudo dpkg -i cloudflared.deb

      - name: Configure SSH
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          DEPLOY_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$DEPLOY_SSH_KEY" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519
          printf '%s\n' "$DEPLOY_KNOWN_HOSTS" > ~/.ssh/known_hosts
          cat > ~/.ssh/config <<EOF
          Host deploy-target
            HostName $DEPLOY_HOST
            User deploy
            IdentityFile ~/.ssh/id_ed25519
            IdentitiesOnly yes
            StrictHostKeyChecking yes
            BatchMode yes
            ProxyCommand cloudflared access ssh --hostname %h
          EOF

      - name: Redeploy
        env:
          TUNNEL_SERVICE_TOKEN_ID: ${{ secrets.CF_ACCESS_CLIENT_ID }}
          TUNNEL_SERVICE_TOKEN_SECRET: ${{ secrets.CF_ACCESS_CLIENT_SECRET }}
        # Perintah apa pun diabaikan; forced command di server yang menentukan.
        run: ssh deploy-target redeploy
```

Secrets yang dibutuhkan sama dengan website ini (`DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`, `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET`), dengan key dan service token milik repo itu sendiri. `DEPLOY_KNOWN_HOSTS` sama untuk semua repo karena server-nya sama.

**Rollback**: jalankan ulang (re-run) workflow dari commit lama. Job build akan menimpa tag `:main` dengan image commit itu, lalu redeploy menariknya. Untuk rollback darurat langsung dari server, ganti `image:` ke tag `:<sha>` lama lalu `docker compose up -d`.

---

## 10. Database bersama

Satu instance Postgres untuk semua project, dengan **database dan role terpisah per aplikasi**. Ini lebih hemat RAM daripada satu Postgres per project, dan hanya ada satu hal yang perlu di-dump saat backup.

`/opt/stack/postgres/compose.yaml`:

```yaml
name: postgres

services:
  postgres:
    image: postgres:18-alpine
    container_name: postgres
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
    secrets: [pg_password]
    volumes:
      # Mulai Postgres 18, image resmi menyimpan data di bawah /var/lib/postgresql
      # (bukan .../data), supaya upgrade versi mayor bisa memakai pg_upgrade.
      - pgdata:/var/lib/postgresql
    networks: [db]
    # Disetel untuk RAM 3,3 GiB: buffer kecil dan koneksi dibatasi, karena
    # setiap koneksi Postgres adalah proses terpisah yang memakan memori.
    command:
      - postgres
      - -c
      - shared_buffers=128MB
      - -c
      - effective_cache_size=512MB
      - -c
      - work_mem=4MB
      - -c
      - max_connections=40
    mem_limit: 512m
    shm_size: 128mb
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U postgres']
      interval: 10s
      timeout: 5s
      retries: 5

networks:
  db:
    external: true

secrets:
  pg_password:
    file: ./pg_password.txt

volumes:
  pgdata:
```

```bash
cd /opt/stack/postgres
openssl rand -base64 32 > pg_password.txt && chmod 600 pg_password.txt
docker compose up -d
```

Membuat database untuk aplikasi baru:

```bash
pw=$(openssl rand -hex 24)
docker exec -i postgres psql -U postgres <<SQL
CREATE ROLE todo LOGIN PASSWORD '$pw';
CREATE DATABASE todo OWNER todo;
REVOKE ALL ON DATABASE todo FROM PUBLIC;
SQL
echo "DATABASE_URL=postgres://todo:$pw@postgres:5432/todo" >> /opt/stack/apps/todo/.env
```

`REVOKE ... FROM PUBLIC` mencegah role aplikasi lain terhubung ke database ini.

Postgres tidak mempublikasikan port dan network `db` tidak terjangkau dari luar. Untuk administrasi, masuk lewat container:

```bash
docker exec -it postgres psql -U postgres -d todo
```

Redis atau layanan bersama lain mengikuti pola yang sama: satu folder di `/opt/stack/`, bergabung ke network `db`, tanpa `ports`.

---

## 11. Backup

| Yang di-backup | Kenapa |
|---|---|
| `/opt/stack` | Semua config, `.env`, secrets, dan `data/` milik aplikasi |
| Dump Postgres | File data Postgres yang sedang berjalan tidak konsisten jika disalin mentah |
| `/etc/cloudflared`, `/home/deploy/.ssh`, `/usr/local/bin`, `/etc/sudoers.d` | Kecil, dan merepotkan jika harus dibuat ulang |

Yang **tidak** di-backup: `/srv` (CI bisa membangunnya ulang) dan image Docker (ada di GHCR).

Pakai [restic](https://restic.net): terenkripsi, deduplikasi, dan bisa menyimpan ke disk eksternal maupun object storage (Backblaze B2, Cloudflare R2). Ikuti aturan 3-2-1: idealnya satu salinan di disk USB lokal dan satu di luar rumah.

```bash
sudo apt install -y restic
```

`/etc/restic.env` (mode `0600`, owner root):

```bash
RESTIC_REPOSITORY=s3:https://<account-id>.r2.cloudflarestorage.com/fairy-vearth-backup
RESTIC_PASSWORD_FILE=/etc/restic.password
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
```

```bash
sudo sh -c 'openssl rand -base64 32 > /etc/restic.password && chmod 600 /etc/restic.password'
sudo sh -c 'set -a; . /etc/restic.env; restic init'
```

> Simpan isi `/etc/restic.password` di password manager. Tanpa password itu, backup tidak bisa dibuka, termasuk oleh Anda sendiri.

`/usr/local/bin/backup`:

```bash
#!/usr/bin/env bash
set -euo pipefail
set -a; . /etc/restic.env; set +a

dump_dir=/var/backups/postgres
install -d -m 0700 "$dump_dir"
docker exec postgres pg_dumpall -U postgres | gzip > "$dump_dir/all.sql.gz.tmp"
mv "$dump_dir/all.sql.gz.tmp" "$dump_dir/all.sql.gz"

restic backup \
  /opt/stack /var/backups/postgres \
  /etc/cloudflared /home/deploy/.ssh /usr/local/bin /etc/sudoers.d \
  --exclude-caches
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

# Heartbeat: healthchecks.io mengirim email jika ping ini tidak datang.
curl -fsS -m 10 --retry 5 "https://hc-ping.com/<uuid>" > /dev/null || true
```

Jadwalkan dengan systemd timer, `/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Nightly restic backup
Wants=network-online.target
After=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup
```

`/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Run backup nightly

[Timer]
OnCalendar=*-*-* 03:00
Persistent=true
RandomizedDelaySec=10m

[Install]
WantedBy=timers.target
```

```bash
sudo chmod 0755 /usr/local/bin/backup
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
sudo systemctl start backup.service && journalctl -u backup.service -n 50
```

`Persistent=true` menjalankan backup yang terlewat begitu server menyala lagi, misalnya setelah mati listrik semalaman.

**Uji restore** setidaknya sekali, sekarang, bukan saat butuh:

```bash
sudo sh -c 'set -a; . /etc/restic.env; restic snapshots'
sudo sh -c 'set -a; . /etc/restic.env; restic restore latest --target /tmp/restore-test'
```

---

## 12. Monitoring dan perawatan

### Pemantauan

- **Uptime dari luar**: daftarkan setiap domain di layanan gratis seperti UptimeRobot atau Better Stack. Monitor harus berada di luar rumah. Monitor yang berjalan di server yang sama tidak bisa memberi tahu bahwa server itu mati.
- **Backup**: heartbeat healthchecks.io di script backup ([§11](#11-backup)).
- **Resource**: `htop`, `docker stats`, `ncdu /` untuk disk. Jika ingin dashboard, [Beszel](https://beszel.dev) cukup ringan untuk satu server.

### Cek resource

Jalankan setelah menambah project baru, dan sesekali untuk memastikan server masih dalam anggaran [§2.1](#21-resource-dan-anggaran-memori).

**Memori**

```bash
free -h                                          # "available" adalah RAM yang benar-benar masih bisa dipakai
docker stats --no-stream \
  --format 'table {{.Name}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.CPUPerc}}'   # pemakaian vs limit per container

# Total mem_limit semua container, untuk dibandingkan dengan anggaran
docker ps -q | xargs docker inspect -f '{{.Name}} {{.HostConfig.Memory}}' \
  | awk '{printf "%-28s %6.0f MiB\n", $1, $2/1048576; t+=$2} END {printf "%-28s %6.0f MiB\n", "TOTAL", t/1048576}'
```

Container dengan nilai `0 MiB` belum punya `mem_limit`.

**Swap**

```bash
swapon --show                                    # pemakaian zram (PRIO 100) dan swap disk
zramctl                                          # DATA vs COMPR menunjukkan rasio kompresi zram
```

Swap disk (`/swap.img`) yang terus terisi adalah tanda RAM sudah tidak cukup.

**Proses yang dimatikan karena kehabisan memori (OOM)**

```bash
journalctl -k --since '7 days ago' | grep -i 'out of memory'
docker inspect -f '{{.Name}} OOMKilled={{.State.OOMKilled}} restarts={{.RestartCount}}' $(docker ps -aq)
```

Container dengan `OOMKilled=true` atau `restarts` yang terus naik perlu limit lebih besar, atau aplikasinya perlu diperbaiki.

**CPU dan suhu**

```bash
uptime                                           # load average; di atas 4 (jumlah core) berarti CPU antre
top -o %CPU                                      # proses paling sibuk; tekan q untuk keluar
cat /sys/class/thermal/thermal_zone*/temp        # mili-derajat Celsius; 50000 = 50 °C
```

**Disk**

```bash
df -h /                                          # jaga pemakaian di bawah 80%
docker system df                                 # ruang untuk image, container, volume
sudo ncdu -x /                                   # telusuri folder yang paling besar
journalctl --disk-usage                          # ukuran log sistem (dibatasi 500 MB di §3.6)
```

**Baterai**

```bash
upower -i "$(upower -e | grep -m1 BAT)" | grep -E 'state|percentage|capacity'
```

`capacity` adalah kesehatan baterai dibanding kondisi baru. Jika angkanya turun drastis, cek fisik baterai untuk tanda menggembung.

### Perintah sehari-hari

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'      # semua container dan health
docker compose -f /opt/stack/edge/compose.yaml logs -f   # access log semua situs
docker compose -f /opt/stack/apps/todo/compose.yaml logs -f --tail 100
journalctl -u cloudflared -f                             # status tunnel
df -h && docker system df                                # pemakaian disk
```

### Perawatan berkala

| Kapan | Apa |
|---|---|
| Otomatis harian | Security update OS, backup, `docker image prune` setiap redeploy |
| Bulanan | `docker compose pull && docker compose up -d` di `edge/` dan `postgres/` untuk patch image. `sudo apt upgrade` untuk Docker dan cloudflared |
| Per 6 bulan | Uji restore backup. Tinjau `authorized_keys` dan service token Access, cabut milik project yang sudah tidak ada |
| Upgrade versi mayor Postgres | Rencanakan: `pg_dumpall`, ganti tag image, restore. Jangan sekadar mengganti tag |

---

## 13. Checklist menambah project baru

**Situs statis** (`<nama>.indraarianggi.xyz`):





- [ ] `sudo install -d -m 0755 -o deploy -g deploy /srv/<nama>.indraarianggi.xyz/site`
- [ ] Buat key baru, tambah baris `rrsync` ke `/home/deploy/.ssh/authorized_keys`
- [ ] Buat `sites/<nama>.caddy` dengan `import static ...`, lalu validate dan reload Caddy
- [ ] (Opsional) service token Access baru, tambahkan ke policy `ssh.indraarianggi.xyz`
- [ ] Secrets di repo, salin workflow, push
- [ ] Daftarkan di monitor uptime

**Aplikasi dinamis**:





- [ ] Repo punya `Dockerfile`, endpoint health, konfigurasi lewat env
- [ ] `/opt/stack/apps/<nama>/compose.yaml` dan `.env` (mode `600`), dengan `mem_limit` yang masih muat di anggaran [§2.1](#21-resource-dan-anggaran-memori)
- [ ] Database dan role di Postgres jika perlu
- [ ] Buat key baru, tambah baris `sudo /usr/local/bin/redeploy <nama>` ke `authorized_keys`
- [ ] Buat `sites/<nama>.caddy` dengan `import app <nama>-web:<port>`, lalu validate dan reload Caddy
- [ ] Secrets di repo, workflow build + redeploy, push
- [ ] Daftarkan di monitor uptime

Yang **tidak** perlu disentuh: DNS, config cloudflared, router, firewall.

---

## 14. Troubleshooting

| Gejala | Kemungkinan penyebab | Cek |
|---|---|---|
| Halaman error Cloudflare **1033** | cloudflared tidak berjalan atau tidak tersambung | `systemctl status cloudflared`, `cloudflared tunnel info fairy-vearth` |
| Halaman error Cloudflare **502** | Tunnel jalan, tapi Caddy mati | `curl -I -H 'Host: indraarianggi.xyz' http://127.0.0.1:8080/`, `docker ps` |
| Teks `Not found` polos | Hostname belum punya blok di Caddy, atau typo di nama host | `ls /opt/stack/edge/caddy/sites`, lalu reload Caddy |
| **502** dari Caddy untuk satu aplikasi | Container aplikasi mati, unhealthy, atau tidak bergabung ke network `edge` | `docker ps`, `docker inspect <container> --format '{{json .NetworkSettings.Networks}}'` |
| Situs statis 404 untuk semua halaman | Direktori `/srv/...` kosong (belum ada deploy) atau path di Caddy salah | `ls /srv/<domain>/site` |
| Deploy CI: `invalid rsync-command syntax or options` | Opsi rsync yang tidak diizinkan rrsync | Lihat bagian *Transport constraints* di `deploy/README.md` |
| Deploy CI: `Host key verification failed` | Server diinstal ulang, host key berubah | Perbarui secret `DEPLOY_KNOWN_HOSTS` |
| Deploy CI: macet di `ssh` | Service token salah, atau Access application belum ada | Zero Trust, Access, Applications, cek log *Access* |
| Log Caddy berisi IP Docker, bukan IP pengunjung | Blok `servers` global hilang | Lihat [§6.2](#62-caddyfile-utama) |

---

## Catatan untuk repo ini

Setup per-situs di `deploy/` dibuat sebelum ada edge proxy bersama. Dengan arsitektur di atas:

- `deploy/compose.yaml` dan `deploy/Caddyfile` **digantikan** oleh `/opt/stack/edge/` ([§6](#6-edge-proxy-satu-caddy-untuk-semua-project)). Aturan cache dan halaman 404-nya sudah dipindahkan ke snippet `static` dan `astro_cache`.
- `deploy/cloudflared/config.yml` **digantikan** oleh config tunnel server-wide ([§7.4](#74-config-tunnel)), yang menambah wildcard.
- `.github/workflows/deploy.yml`, user `deploy`, rrsync, dan Cloudflare Access **tidak berubah**.

Jalankan hanya salah satu dari keduanya. Caddy lama dan Caddy edge sama-sama memakai `127.0.0.1:8080`, jadi menjalankan keduanya bersamaan akan gagal.
