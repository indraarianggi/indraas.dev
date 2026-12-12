# VPS: Migrasi dari Home Server dan Hosting Multi-Project

Guide ini memindahkan deployment website ini dari home server `fairy-vearth` ke VPS baru, sekaligus pindah domain dari `indraarianggi.xyz` ke **`indraas.dev`**. Jalur masuknya tetap **Cloudflare Tunnel**, jadi VPS tidak membuka satu port pun ke internet walaupun punya IP publik.

VPS ini juga disiapkan untuk menampung banyak project sekaligus: situs statis lain, aplikasi dinamis dalam container, database bersama, dan **Hermes Agent** (Nous Research).

Dokumen ini berdiri sendiri. `docs/home-server.md` tetap berguna sebagai referensi, karena sebagian besar pola (Caddy edge, rrsync, redeploy) sama persis.

## Daftar isi

0. [Ringkasan migrasi](#0-ringkasan-migrasi)
1. [Arsitektur](#1-arsitektur)
2. [Persiapan di panel provider VPS](#2-persiapan-di-panel-provider-vps)
3. [Login pertama, user admin, hardening](#3-login-pertama-user-admin-hardening)
4. [Akses admin lewat Tailscale, lalu tutup port 22](#4-akses-admin-lewat-tailscale-lalu-tutup-port-22)
5. [Swap, log, dan update otomatis](#5-swap-log-dan-update-otomatis)
6. [Docker](#6-docker)
7. [Struktur direktori dan network](#7-struktur-direktori-dan-network)
8. [Edge proxy: satu Caddy untuk semua project](#8-edge-proxy-satu-caddy-untuk-semua-project)
9. [Cloudflare: domain `indraas.dev` dan Tunnel](#9-cloudflare-domain-indraasdev-dan-tunnel)
10. [Cloudflare Access untuk jalur deploy](#10-cloudflare-access-untuk-jalur-deploy)
11. [Pola A: situs statis (website ini)](#11-pola-a-situs-statis-website-ini)
12. [Perubahan di repository dan GitHub](#12-perubahan-di-repository-dan-github)
13. [Cutover: redirect domain lama dan matikan home server](#13-cutover-redirect-domain-lama-dan-matikan-home-server)
14. [Pola B: aplikasi dinamis (container)](#14-pola-b-aplikasi-dinamis-container)
15. [Database bersama](#15-database-bersama)
16. [Hermes Agent](#16-hermes-agent)
17. [Backup](#17-backup)
18. [Monitoring dan perawatan](#18-monitoring-dan-perawatan)
19. [Checklist menambah project baru](#19-checklist-menambah-project-baru)
20. [Troubleshooting](#20-troubleshooting)

---

## 0. Ringkasan migrasi

Urutan kerjanya dibuat supaya website lama **tetap hidup** sampai yang baru terbukti jalan:

| Fase | Apa | Website lama |
|---|---|---|
| 1. Fondasi VPS | §2 sampai §8: OS, hardening, Tailscale, Docker, Caddy | Tetap jalan di home server |
| 2. Domain dan tunnel | §9 sampai §10: zone `indraas.dev`, tunnel baru, Access | Tetap jalan |
| 3. Deploy pertama | §11 sampai §12: user deploy, secrets baru, push | Tetap jalan, tapi tidak lagi menerima deploy |
| 4. Cutover | §13: redirect `indraarianggi.xyz` → `indraas.dev` | Berhenti menerima traffic |
| 5. Bersih-bersih | §13: hapus tunnel lama, token, key | Dimatikan |
| 6. Project lain | §14 sampai §16: aplikasi, Postgres, Hermes | — |

Tidak ada downtime, karena kedua domain berbeda: `indraas.dev` sudah bisa dicek penuh sebelum domain lama dialihkan.

---

## 1. Arsitektur

```mermaid
flowchart LR
  visitor[Pengunjung] --> edge["Cloudflare edge<br/>TLS, CDN, DDoS"]
  old["indraarianggi.xyz"] -->|"Redirect Rule 301"| edge
  gha[GitHub Actions] -->|"Access service token"| edge
  edge -.->|"koneksi keluar dari VPS"| cfd
  admin[Laptop admin] -->|"Tailscale"| sshd

  subgraph vps[VPS]
    cfd["cloudflared<br/>(systemd)"]
    cfd -->|"apex + *.indraas.dev"| caddy["Caddy edge<br/>127.0.0.1:8080"]
    cfd -->|"ssh.indraas.dev"| sshd[sshd]
    caddy -->|file_server| static["/srv/&lt;situs&gt;/site"]
    caddy -->|"reverse_proxy<br/>network: edge"| apps[Container aplikasi]
    apps -->|"network: db"| pg[(Postgres)]
    sshd -->|"forced command"| deploy["rrsync / redeploy"]
    hermes["Hermes Agent<br/>(container, outbound saja)"]
  end

  hermes -.->|"API LLM, Telegram"| internet[(Internet)]
```

Satu kalimat: semua traffic web masuk lewat **Cloudflare Tunnel** ke **satu Caddy**, yang memilih tujuan berdasarkan hostname. Admin masuk lewat **Tailscale**. Hermes hanya membuat koneksi keluar.

### Yang berubah dibanding home server

| Hal | Home server | VPS |
|---|---|---|
| IP publik | Tidak ada (CGNAT) | **Ada**. Firewall jadi garis pertahanan yang nyata |
| Akses admin darurat | Duduk di depan laptop | **Web console provider** (butuh password user admin, lihat §3) |
| Hardware | Baterai, lid, suhu | Tidak perlu diurus |
| Hostname | Diatur saat instalasi | Bisa di-reset oleh cloud-init, perlu dikunci (§3.4) |
| Backup tambahan | Disk USB | **Snapshot provider** + restic ke R2/B2 |
| RAM | 3,3 GiB | 8 GB, cukup untuk Hermes dan beberapa aplikasi |

### Kenapa tetap Cloudflare Tunnel walau VPS punya IP publik

| Alasan | Penjelasan |
|---|---|
| IP VPS tidak terekspos | Bot yang memindai IP tidak menemukan port terbuka. DDoS harus lewat Cloudflare dulu |
| Nol port masuk | Firewall cukup `deny all incoming`. Tidak ada sertifikat TLS yang perlu diurus di server |
| Pola deploy sama | `deploy.yml` tidak perlu ditulis ulang. Yang berubah hanya nilai variabel dan secret |
| Pindah VPS lagi itu mudah | Nanti pindah provider cukup memindahkan tunnel. DNS tidak perlu disentuh |

### Konvensi nama

| Hal | Nilai |
|---|---|
| Domain utama | `indraas.dev` |
| Domain lama | `indraarianggi.xyz` (hanya redirect setelah cutover) |
| Hostname VPS | `indraas-vps` (juga nama tunnel; boleh diganti, asal konsisten) |
| User admin | `<admin>` (misalnya `indra`) |
| User deploy | `deploy` |
| Config stack | `/opt/stack/` |
| Situs statis | `/srv/<domain>/site` |
| Hostname deploy | `ssh.indraas.dev` |
| Port edge | `127.0.0.1:8080` |
| Spesifikasi | 2 vCPU, 8 GB RAM |

### Anggaran memori (8 GB)

| Komponen | `mem_limit` | Catatan |
|---|---|---|
| OS, sshd, cloudflared, Tailscale, journald | ~600 MB | Tidak dibatasi, hanya diperkirakan |
| Caddy edge | 128 MB | Cukup untuk banyak situs statis |
| Postgres bersama | 1 GB | `shared_buffers=256MB` |
| Redis (opsional) | 256 MB | Jika ada aplikasi yang butuh |
| Hermes Agent | 2 GB | Naikkan ke 3 sampai 4 GB jika memakai browser tools (Chromium) |
| Aplikasi dinamis | total ≤ 3 GB | Misalnya 6 aplikasi × 512 MB |
| Cadangan | ~1 GB | Page cache, lonjakan sementara, build image kecil |

Aturannya: **total `mem_limit` semua container ≤ 6,5 GB**. Sisanya untuk OS dan cadangan. Dengan 2 vCPU, CPU biasanya habis lebih dulu daripada RAM, jadi aplikasi yang berat CPU sebaiknya juga diberi `cpus: 1.0`.

---

## 2. Persiapan di panel provider VPS

Lakukan di dashboard provider, sebelum login pertama.

1. **OS**: Ubuntu Server **26.04 LTS** (atau 24.04 LTS jika 26.04 belum tersedia). Semua perintah di guide ini berlaku untuk keduanya.
2. **Region**: Singapura atau Jakarta, paling dekat dengan pengunjung dan dengan Anda. Untuk website statis, region tidak terlalu penting karena Cloudflare men-cache-nya. Region baru terasa untuk aplikasi dinamis dan latensi Hermes.
3. **SSH key**: pasang public key dari laptop saat membuat VPS, jika panel menyediakan opsinya.
   ```bash
   # di Mac, jika belum punya key admin
   ssh-keygen -t ed25519 -C '<admin>@mac'
   cat ~/.ssh/id_ed25519.pub         # tempel ke panel provider
   ```
   Jika panel **tidak** punya opsi SSH key, login pertama memakai password root. Itu tidak apa-apa, asalkan key dikirim dengan `ssh-copy-id` di §3.1 **sebelum** login password dimatikan di §3.3.
4. **Hostname**: isi `indraas-vps`.
5. **Firewall provider** (Cloud Firewall, Security Group, atau nama sejenisnya), jika tersedia:
   - Inbound: izinkan **TCP 22 hanya dari IP Anda saat ini** (cek di `curl -4 ifconfig.me`). Aturan ini **dihapus** di §4 setelah Tailscale jalan.
   - Inbound lainnya: tolak semua.
   - Outbound: izinkan semua.
6. **Backup/snapshot otomatis provider**: aktifkan jika murah (biasanya sekitar 20% dari harga VPS). Ini jaring pengaman untuk seluruh disk, melengkapi restic di §17.
7. Catat **IP publik VPS** dan cara membuka **web console / VNC** provider. Console adalah satu-satunya jalan masuk jika SSH dan Tailscale sama-sama gagal.

Firewall provider bekerja **di luar** VPS, jadi tetap melindungi walaupun UFW salah konfigurasi atau Docker menulis aturan iptables sendiri. Sebisa mungkin pakai keduanya.

---

## 3. Login pertama, user admin, hardening

### 3.1 Login sebagai root dan buat user admin

```bash
# dari Mac
ssh root@<ip-vps>
```

Di VPS:

```bash
adduser <admin>                         # isi password KUAT, simpan di password manager
usermod -aG sudo <admin>

install -d -m 0700 -o <admin> -g <admin> /home/<admin>/.ssh
```

Lalu pasang key admin. Pilih **salah satu**, sesuai §2 langkah 3:

```bash
# A. Provider SUDAH memasang key di root: salin ke user admin (di VPS)
install -m 0600 -o <admin> -g <admin> /root/.ssh/authorized_keys /home/<admin>/.ssh/authorized_keys

# B. Provider TIDAK punya opsi SSH key: kirim dari Mac (login password masih aktif)
ssh-copy-id <admin>@<ip-vps>
```

Password ini nantinya tidak dipakai untuk SSH (setelah §3.3, SSH hanya menerima key). Fungsinya dua: untuk `sudo`, dan untuk login lewat **web console provider** saat darurat. Tanpa password, console tidak bisa dipakai login.

Buka **terminal baru** di Mac dan pastikan admin bisa masuk **dengan key saja**. Password dimatikan di sisi client, supaya tes ini tidak lolos lewat password:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no <admin>@<ip-vps>
sudo -v                                  # harus meminta password, lalu berhasil
```

Jika hasilnya `Permission denied (publickey)`, **jangan lanjut ke §3.3**. Key belum terpasang: periksa `cat ~/.ssh/authorized_keys` di VPS.

Mulai sekarang semua perintah dijalankan sebagai `<admin>`, bukan root.

### 3.2 Update dan paket dasar

```bash
sudo apt update && sudo apt full-upgrade -y
sudo timedatectl set-timezone Asia/Jakarta
sudo apt install -y curl ca-certificates gnupg rsync ufw unattended-upgrades htop ncdu jq
sudo reboot
```

### 3.3 SSH: hanya key, tanpa root

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers <admin> deploy
EOF

sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|allowusers'
```

> **Jangan tutup sesi SSH yang sedang aktif.** Buka terminal baru dan pastikan `ssh <admin>@<ip-vps>` masih berhasil sebelum keluar.
>
> Jika sudah terlanjur terkunci (`Permission denied (publickey)`), masuk lewat web console provider sebagai `<admin>`. Ubah `PasswordAuthentication no` menjadi `yes` di file di atas, `sudo systemctl restart ssh`, jalankan `ssh-copy-id <admin>@<ip-vps>` dari Mac, tes login dengan key, lalu kembalikan ke `no`.

Nama file diawali `10-` dengan sengaja. sshd memakai nilai **pertama** yang ditemukan, dan image cloud Ubuntu biasanya membawa `50-cloud-init.conf` yang berisi `PasswordAuthentication yes`. Prefix angka kecil memastikan hardening menang.

Setelah login admin terbukti berhasil, hapus key root (opsional, karena root sudah tidak bisa login):

```bash
sudo rm /root/.ssh/authorized_keys
```

### 3.4 Kunci hostname

Di banyak VPS, cloud-init menulis ulang hostname setiap boot. Kunci supaya tetap `indraas-vps`:

```bash
sudo hostnamectl set-hostname indraas-vps
echo 'preserve_hostname: true' | sudo tee /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg
grep -q indraas-vps /etc/hosts || echo '127.0.1.1 indraas-vps' | sudo tee -a /etc/hosts
```

### 3.5 Firewall (UFW), tahap 1

Sementara Tailscale belum ada, SSH publik masih dibutuhkan:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp                    # SEMENTARA, dihapus di §4
sudo ufw enable
sudo ufw status verbose
```

Tunnel hanya membutuhkan koneksi keluar, jadi port 80 dan 443 **tidak** perlu dibuka, sekarang maupun nanti.

Sampai §4 selesai, SSH publik akan didatangi bot. Itu tidak berbahaya karena password login sudah mati, tapi selesaikan §4 di hari yang sama.

---

## 4. Akses admin lewat Tailscale, lalu tutup port 22

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh=false
sudo ufw allow in on tailscale0
tailscale ip -4                          # 100.x.y.z
```

Di [admin console Tailscale](https://login.tailscale.com/admin/machines):

- Pastikan device bernama `indraas-vps`.
- Menu `⋯` → **Disable key expiry**. Tanpa ini, server terputus dari tailnet setelah 180 hari.

Tes dari Mac yang terhubung ke tailnet yang sama:

```bash
ssh <admin>@indraas-vps                  # lewat MagicDNS
```

Untuk kenyamanan, tambahkan ke `~/.ssh/config` di Mac:

```sshconfig
Host vps
  HostName indraas-vps
  User <admin>
```

**Hanya setelah SSH lewat Tailscale terbukti berhasil**, tutup SSH publik:

```bash
sudo ufw delete allow 22/tcp
sudo ufw status verbose                  # tersisa: tailscale0
```

Lalu di panel provider, **hapus aturan inbound TCP 22** dari firewall provider. Sekarang VPS tidak punya port terbuka sama sekali ke internet.

Cek dari Mac, dengan Tailscale dimatikan sebentar:

```bash
nc -vz -w 5 <ip-vps> 22                  # harus timeout
```

Tailscale tetap bisa tersambung tanpa port masuk, karena memakai NAT traversal atau relay DERP. Jika ingin koneksi langsung yang lebih cepat, boleh izinkan **UDP 41641** inbound di kedua firewall. Ini opsional.

| Jalur | Dipakai oleh | Lewat |
|---|---|---|
| `indraas-vps` (Tailscale) | Anda, sehari-hari | Tailscale |
| Web console provider | Anda, darurat | Browser, password user admin |
| `ssh.indraas.dev` | GitHub Actions saja | Cloudflare Tunnel + Access (§10) |

---

## 5. Swap, log, dan update otomatis

### 5.1 Swap file

RAM 8 GB jarang habis, tapi swap kecil mencegah OOM killer langsung mematikan proses saat ada lonjakan sesaat.

**Cek dulu apakah swap sudah ada.** Installer Ubuntu dan banyak image VPS sudah membuat `/swap.img`:

```bash
swapon --show
```

- **Ada output** (misalnya `/swap.img 2G`): swap sudah ada. Lewati pembuatan swap file di bawah, langsung ke bagian `vm.swappiness`.
- **Kosong**: buat swap file:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Dalam kedua kasus, atur supaya swap hanya dipakai jika benar-benar perlu:

```bash
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf
sudo sysctl --system
swapon --show                  # harus SATU baris swap
```

Jika ternyata ada dua baris (`/swap.img` dan `/swapfile`), hapus yang dibuat belakangan:

```bash
sudo swapoff /swapfile
sudo sed -i '\|^/swapfile |d' /etc/fstab
sudo rm /swapfile
```

### 5.2 Batasi ukuran log sistem

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=500M\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
sudo systemctl restart systemd-journald
```

### 5.3 Update keamanan otomatis

```bash
sudo dpkg-reconfigure -plow unattended-upgrades     # pilih "Yes"

sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local <<'EOF'
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
EOF
```

Reboot jam 04:00 WIB, setelah backup jam 03:00 (§17). Semua container memakai `restart: unless-stopped`, dan Docker, cloudflared, serta Tailscale aktif saat boot, jadi semuanya kembali hidup sendiri.

---

## 6. Docker

Pakai repo resmi Docker, bukan paket `docker.io` dari Ubuntu:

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

Config daemon:

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true,
  "ip": "127.0.0.1"
}
EOF

sudo systemctl enable --now docker
sudo systemctl restart docker
sudo docker run --rm hello-world
```

| Opsi | Fungsi |
|---|---|
| `log-driver` + `log-opts` | Log container dibatasi 30 MB per container. Tanpa ini, container yang cerewet bisa memenuhi disk |
| `live-restore` | Container tetap jalan saat daemon Docker di-restart atau di-upgrade |
| **`ip: 127.0.0.1`** | **Pengaman penting untuk VPS.** Port yang dipublikasikan tanpa IP (`ports: "3000:3000"`) di-bind ke loopback, bukan `0.0.0.0` |

> **Docker mengabaikan UFW.** Docker menulis aturan iptables sendiri, jadi `ports: "3000:3000"` tanpa `127.0.0.1:` akan terbuka ke internet walaupun UFW bilang `deny`. Di home server di belakang CGNAT ini hanya teori. Di VPS dengan IP publik, ini celah nyata. Opsi `"ip"` di atas menutupnya sebagai default, dan firewall provider (§2) menutupnya sekali lagi dari luar. Meski begitu, guide ini tetap selalu menulis `127.0.0.1:` secara eksplisit.

Izinkan user admin memakai Docker tanpa `sudo`:

```bash
sudo usermod -aG docker <admin>
exit                                     # login ulang agar grup baru terbaca
ssh vps
docker ps                                # tanpa error permission
```

Grup `docker` **setara root**. Untuk admin yang sudah punya `sudo`, ini tidak menambah risiko. User `deploy` dan Hermes **tidak pernah** dimasukkan ke grup ini.

---

## 7. Struktur direktori dan network

```text
/opt/stack/
├── edge/                       # Caddy, satu untuk semua project
│   ├── compose.yaml
│   └── caddy/
│       ├── Caddyfile           # global + snippet + fallback
│       └── sites/
│           ├── indraas.dev.caddy
│           └── <app>.caddy
├── postgres/                   # database bersama
│   ├── compose.yaml
│   └── pg_password.txt
├── hermes/                     # Hermes Agent
│   ├── compose.yaml
│   ├── .env                    # UID/GID untuk compose
│   └── data/                   # ~/.hermes milik agent: config, .env API key, memori
└── apps/
    └── <app>/                  # satu folder per aplikasi dinamis
        ├── compose.yaml
        ├── .env
        └── data/

/srv/
└── indraas.dev/site/           # hasil build situs statis (diisi oleh CI)
```

Aturannya: config dan data penting ada di `/opt/stack` (di-backup). Hasil build ada di `/srv` (tidak di-backup, karena CI bisa membuatnya ulang).

```bash
sudo install -d -m 0755 -o <admin> -g <admin> \
  /opt/stack \
  /opt/stack/edge \
  /opt/stack/edge/caddy \
  /opt/stack/edge/caddy/sites \
  /opt/stack/postgres \
  /opt/stack/hermes \
  /opt/stack/apps
ls -ld /opt/stack /opt/stack/*/ /opt/stack/edge/caddy /opt/stack/edge/caddy/sites
```

`install -d` hanya menerapkan pemilik dan permission ke folder yang disebut eksplisit, jadi setiap tingkat ditulis satu per satu.

Network Docker:

```bash
docker network create edge
docker network create --internal db
docker network create hermes
```

| Network | Anggota | Sifat |
|---|---|---|
| `edge` | Caddy + semua aplikasi web | Caddy menjangkau aplikasi lewat nama container, tanpa port yang dipublikasikan |
| `db` | Postgres/Redis + aplikasi yang butuh database | `--internal`: tidak punya jalur ke internet |
| `hermes` | Hermes saja | Bisa keluar ke internet, tapi tidak bisa melihat container lain |

---

## 8. Edge proxy: satu Caddy untuk semua project

### 8.1 Compose

`/opt/stack/edge/compose.yaml`:

```yaml
name: edge

services:
  caddy:
    image: caddy:2-alpine
    container_name: edge-caddy
    restart: unless-stopped
    # Loopback saja: cloudflared menjangkau ini, internet tidak.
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

### 8.2 Caddyfile utama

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

# Situs statis. Argumen: direktori root. Membutuhkan 404.html di root situs.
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

### 8.3 Menjalankan dan me-reload

```bash
cd /opt/stack/edge
docker compose up -d

# Setiap kali mengubah file di caddy/:
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

`reload` mengganti config tanpa memutus koneksi. Jika config baru tidak valid, Caddy menolaknya dan tetap memakai config lama.

Cek cepat bahwa Caddy hidup (hasilnya `Not found`, karena belum ada site):

```bash
curl -s -H 'Host: apa.saja' http://127.0.0.1:8080/
```

---

## 9. Cloudflare: domain `indraas.dev` dan Tunnel

### 9.1 Tambahkan zone `indraas.dev`

Pakai akun Cloudflare yang sama dengan `indraarianggi.xyz`, supaya Zero Trust, service token, dan Access bisa dipakai bersama.

1. Dashboard Cloudflare → **Add a domain** → `indraas.dev` → plan **Free**.
2. Ganti nameserver di registrar `indraas.dev` dengan dua nameserver dari Cloudflare.
3. Tunggu status **Active**.
4. Hapus record bawaan registrar (parking page), jika ada.

Pengaturan yang disarankan:

| Menu | Pengaturan |
|---|---|
| SSL/TLS → Overview | Mode **Full**. Tunnel sudah terenkripsi end-to-end, jadi mode ini hanya berlaku untuk origin non-tunnel |
| SSL/TLS → Edge Certificates | **Always Use HTTPS**: on. **Minimum TLS Version**: 1.2 |
| Security → Bots | **Bot Fight Mode: off**. Fitur ini menantang `curl` di step verifikasi workflow, dan plan Free tidak bisa membuat pengecualian |

**Catatan `.dev`:** seluruh TLD `.dev` masuk daftar **HSTS preload** di semua browser modern. Browser tidak pernah membuka `http://indraas.dev`, dan langsung memakai HTTPS. Cloudflare menangani sertifikatnya, jadi tidak ada yang perlu dilakukan. Dampaknya hanya satu: tidak ada fallback HTTP sama sekali, termasuk saat debugging. Pengaturan HSTS di Cloudflare juga tidak lagi penting untuk domain ini.

Universal SSL mencakup `indraas.dev` dan `*.indraas.dev` (satu level). Subdomain bertingkat seperti `api.todo.indraas.dev` **tidak** tercakup, jadi pakai pola `todo-api.indraas.dev`.

### 9.2 Install cloudflared

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt update && sudo apt install -y cloudflared
```

cloudflared dijalankan sebagai service systemd di host, bukan container, karena ia harus menjangkau `localhost:22` (sshd) selain Caddy.

### 9.3 Buat tunnel baru dan record DNS

Buat **tunnel baru**, jangan memakai ulang tunnel `fairy-vearth`. Dengan begitu home server tetap jalan sampai cutover, dan keduanya bisa dimatikan atau dihidupkan secara terpisah.

```bash
cloudflared tunnel login                  # buka URL yang dicetak di browser Mac, pilih zone indraas.dev
cloudflared tunnel create indraas-vps     # mencetak UUID tunnel
cloudflared tunnel route dns indraas-vps indraas.dev
cloudflared tunnel route dns indraas-vps www.indraas.dev
cloudflared tunnel route dns indraas-vps '*.indraas.dev'
cloudflared tunnel route dns indraas-vps ssh.indraas.dev
```

`tunnel login` menyimpan `~/.cloudflared/cert.pem` untuk zone yang dipilih. Karena itu `route dns` hanya bisa membuat record di `indraas.dev`. Record untuk zone lain dibuat manual di dashboard (lihat §13).

Jika perintah wildcard ditolak, buat manual di dashboard DNS `indraas.dev`: type `CNAME`, name `*`, target `<UUID>.cfargotunnel.com`, **Proxied**.

### 9.4 Config tunnel

`/etc/cloudflared/config.yml`:

```yaml
tunnel: <UUID>
credentials-file: /etc/cloudflared/credentials.json

ingress:
  # Jalur deploy CI. Dijaga Cloudflare Access (service token), lalu SSH key.
  - hostname: ssh.indraas.dev
    service: ssh://localhost:22

  # Semua traffic web ke satu Caddy; Caddy yang memilih situs berdasarkan Host.
  - hostname: indraas.dev
    service: http://localhost:8080
  - hostname: '*.indraas.dev'
    service: http://localhost:8080

  # Wajib: catch-all untuk hostname yang tidak cocok.
  - service: http_status:404
```

Urutan penting: cloudflared mencocokkan aturan dari atas, jadi `ssh.` harus berada sebelum wildcard.

> **Siapkan Access (§10) sebelum menjalankan `service install` di bawah**, atau paling lambat segera setelahnya. Tanpa Access application, `ssh.indraas.dev` meneruskan siapa saja ke sshd. sshd tetap menolak tanpa key, tapi bot akan mulai mencoba.

```bash
sudo install -d -m 0755 /etc/cloudflared
sudo install -m 0600 ~/.cloudflared/<UUID>.json /etc/cloudflared/credentials.json
sudoedit /etc/cloudflared/config.yml              # tempel config di atas

cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://ssh.indraas.dev
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://apa.indraas.dev

sudo cloudflared --config /etc/cloudflared/config.yml service install
sudo systemctl enable --now cloudflared
cloudflared tunnel info indraas-vps               # harus ada koneksi aktif
```

Tes dari Mac (masih `Not found`, karena belum ada site, tapi itu bukti tunnel → Caddy sudah jalan):

```bash
curl -sI https://coba.indraas.dev | head -1       # HTTP/2 404
```

Setelah ini, menambah subdomain baru **tidak** pernah butuh perubahan di DNS maupun cloudflared. Cukup tambah blok Caddy.

---

## 10. Cloudflare Access untuk jalur deploy

`ssh.indraas.dev` adalah jalur khusus GitHub Actions untuk mengirim hasil build ke VPS. Tiga lapis kunci melindunginya:

| Lapisan | Siapa yang lolos |
|---|---|
| Cloudflare Access | Hanya pemegang service token (secret GitHub). Selain itu ditolak di Cloudflare |
| SSH key user `deploy` | Hanya pemegang private key (secret GitHub) |
| Forced command (`rrsync -wo` atau `redeploy`) | Kalaupun kedua kunci bocor, key hanya bisa menulis ke satu folder atau me-redeploy satu aplikasi |

### 10.1 Service token

Zero Trust sudah aktif dari setup home server. Ada dua pilihan:

- **Pakai ulang token `github-indraarianggi.xyz`** (disarankan, jika belum kedaluwarsa). Repository-nya sama, jadi prinsip "satu token per repo" tetap terpenuhi, dan secret `CF_ACCESS_CLIENT_ID`/`CF_ACCESS_CLIENT_SECRET` tidak perlu diganti.
- **Buat token baru**: Zero Trust → **Access controls** → **Service credentials** → **Service Tokens** → **Create Service Token**. Name sesuai repo, duration **1 year**, dan salin Client Secret sekarang juga, karena hanya ditampilkan sekali.

Cek tanggal kedaluwarsa token lama di halaman Service Tokens, lalu pasang pengingat di kalender.

### 10.2 Access application untuk `ssh.indraas.dev`

1. Zero Trust → **Access controls** → **Applications** → **Create new application** → **Self-hosted and private**.
2. **Add public hostname**: subdomain `ssh`, domain `indraas.dev`, path kosong.
3. **Application name**: `Deploy SSH (VPS)`.
4. **Access policies** → policy baru:

   | Kolom | Nilai |
   |---|---|
   | Policy name | `GitHub Actions deploy` |
   | Action | **Service Auth** |
   | Include, selector | **Service Token** |
   | Include, value | token dari §10.1 |

5. **Additional settings**: aktifkan **401 responses for Service Auth policies** jika ada.
6. **Create**.

Action harus **Service Auth**, bukan *Allow*. Dengan *Allow*, Cloudflare menampilkan halaman login ke GitHub Actions, dan deploy macet. Jangan pakai selector *Any Access Service Token*.

Jangan buat Access application untuk `indraas.dev` itu sendiri, kecuali Anda ingin website ikut dikunci.

### 10.3 Verifikasi

Tanpa token, Cloudflare menolak:

```bash
curl -sI https://ssh.indraas.dev | head -1        # HTTP/2 401 (atau 302 ke halaman login)
```

Dengan token, koneksi tembus sampai sshd. Pastikan `cloudflared` terpasang di Mac (`brew install cloudflared`):

```bash
export TUNNEL_SERVICE_TOKEN_ID='<Client ID>'
export TUNNEL_SERVICE_TOKEN_SECRET='<Client Secret>'
ssh -o ProxyCommand='cloudflared access ssh --hostname %h' deploy@ssh.indraas.dev
unset TUNNEL_SERVICE_TOKEN_ID TUNNEL_SERVICE_TOKEN_SECRET
```

Saat ditanya fingerprint, cocokkan dengan hasil perintah ini di VPS, lalu jawab `yes` hanya jika sama:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Sebelum user `deploy` disiapkan, hasil yang **benar** adalah `Permission denied (publickey).`. Pesan itu berasal dari sshd di VPS, artinya Access dan tunnel sudah dilewati.

---

## 11. Pola A: situs statis (website ini)

### 11.1 User deploy

Satu user `deploy` untuk semua project. Setiap repo punya key sendiri yang dikunci ke direktori atau aplikasinya.

```bash
sudo useradd --create-home --shell /bin/bash deploy
sudo install -d -m 0700 -o deploy -g deploy /home/deploy/.ssh
sudo install -m 0600 -o deploy -g deploy /dev/null /home/deploy/.ssh/authorized_keys
sudo install -d -m 0755 -o deploy -g deploy /srv/indraas.dev /srv/indraas.dev/site
command -v rrsync                                  # harus: /usr/bin/rrsync
```

User `deploy` tidak punya password, jadi tidak bisa login lewat console provider maupun `su`.

### 11.2 Deploy key baru

VPS baru berarti **key baru**. Key lama untuk home server dicabut saat bersih-bersih (§13.4).

Di Mac:

```bash
ssh-keygen -t ed25519 -C deploy@indraas.dev -f ~/.ssh/deploy_indraas_dev -N ''
scp ~/.ssh/deploy_indraas_dev.pub vps:/tmp/
```

Di VPS:

```bash
line="command=\"/usr/bin/rrsync -wo /srv/indraas.dev/site\",no-agent-forwarding,no-port-forwarding,no-pty,no-user-rc,no-X11-forwarding $(cat /tmp/deploy_indraas_dev.pub)"
printf '%s\n' "$line" | sudo tee -a /home/deploy/.ssh/authorized_keys > /dev/null
rm /tmp/deploy_indraas_dev.pub

sudo cat /home/deploy/.ssh/authorized_keys          # satu baris panjang per key
```

Selalu `tee -a` (append), jangan pernah menimpa file ini. Project lain menyimpan barisnya di file yang sama.

Tes dari Mac:

```bash
export TUNNEL_SERVICE_TOKEN_ID='<Client ID>' TUNNEL_SERVICE_TOKEN_SECRET='<Client Secret>'
ssh -i ~/.ssh/deploy_indraas_dev \
  -o ProxyCommand='cloudflared access ssh --hostname %h' \
  deploy@ssh.indraas.dev 'echo SHELL-TERBUKA; id'
echo "exit=$?"
unset TUNNEL_SERVICE_TOKEN_ID TUNNEL_SERVICE_TOKEN_SECRET
```

Perintah tes sengaja mencetak sesuatu. Dengan perintah yang diam seperti `true`, key yang tidak terbatas terlihat sama dengan key yang terbatas, karena keduanya tidak mencetak apa pun.

| Hasil | Arti |
|---|---|
| `rrsync error: ...` dan `exit=1` | **Benar.** Key diterima, tapi hanya boleh menjalankan rrsync |
| `SHELL-TERBUKA` dan `uid=...(deploy)` | **Bahaya:** `command=` tidak berlaku. Cek `sudo cat -A /home/deploy/.ssh/authorized_keys`: key tercatat dua kali (salah satunya tanpa `command=`), atau baris terpotong |
| `Permission denied (publickey)` | Key tidak cocok |

### 11.3 Blok Caddy

`/opt/stack/edge/caddy/sites/indraas.dev.caddy`:

```caddyfile
http://indraas.dev {
	import static /srv/indraas.dev/site
	import astro_cache
}

http://www.indraas.dev {
	redir https://indraas.dev{uri} permanent
}
```

```bash
cd /opt/stack/edge
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Sampai deploy pertama, `https://indraas.dev` mengembalikan 404, karena direktori situs masih kosong.

---

## 12. Perubahan di repository dan GitHub

### 12.1 Secrets dan variables GitHub

**Settings → Secrets and variables → Actions.**

Secrets:

| Secret | Aksi | Nilai baru |
|---|---|---|
| `DEPLOY_SSH_KEY` | **Ganti** | `cat ~/.ssh/deploy_indraas_dev` di Mac (seluruh isi, termasuk baris BEGIN/END) |
| `DEPLOY_KNOWN_HOSTS` | **Ganti** | Di VPS: `ssh-keyscan -t ed25519 localhost 2>/dev/null \| sed 's/^localhost/ssh.indraas.dev/'` |
| `CF_ACCESS_CLIENT_ID` | Tetap, kecuali token baru | §10.1 |
| `CF_ACCESS_CLIENT_SECRET` | Tetap, kecuali token baru | §10.1 |

Variables:

| Variable | Nilai baru |
|---|---|
| `SITE_URL` | `https://indraas.dev` |
| `DEPLOY_HOST` | `ssh.indraas.dev` |
| `CF_WEB_ANALYTICS_TOKEN` | Token site baru (lihat §12.3) |

`DEPLOY_KNOWN_HOSTS` diambil langsung dari VPS lewat `localhost`, jadi fingerprint yang dipercaya GitHub tidak pernah melewati jaringan yang bisa disadap.

Begitu variabel ini diganti, deploy berikutnya pergi ke VPS. Home server tetap menyajikan versi terakhirnya di `indraarianggi.xyz` sampai cutover.

### 12.2 Perubahan file di repo

Workflow membaca domain dari variabel, jadi tidak ada perubahan yang wajib agar deploy jalan. Tapi default dan dokumentasi sebaiknya ikut diperbarui, supaya repo tidak menunjuk ke server yang sudah mati:

| File | Perubahan |
|---|---|
| `.github/workflows/deploy.yml` | Default `SITE_URL` → `https://indraas.dev`, default `DEPLOY_HOST` → `ssh.indraas.dev`. Komentar "home server" → "VPS" |
| `deploy/README.md` | Path `/srv/indraarianggi.xyz/site` → `/srv/indraas.dev/site`, hostname, nama key, dan "home server" → "VPS" |
| `deploy/ssh/authorized_keys.example` | Path dan komentar key → `indraas.dev` |
| `README.md` | Kalimat "Production runs on a home server at `https://indraarianggi.xyz`" |
| `src/` | Cari sisa domain lama, misalnya di halaman about atau data profil: `grep -rn 'indraarianggi\.xyz' src public` |

Canonical URL, `sitemap-index.xml`, `robots.txt`, dan RSS feed mengikuti `SITE_URL` secara otomatis lewat `astro.config.mjs`. Step verifikasi workflow juga memastikan sitemap benar-benar memakai domain baru.

### 12.3 Cloudflare Web Analytics

Site Web Analytics terikat ke hostname. Di dashboard Cloudflare → **Analytics & Logs → Web Analytics → Add a site** → `indraas.dev`, lalu salin token baru ke variabel `CF_WEB_ANALYTICS_TOKEN`. Site lama untuk `indraarianggi.xyz` bisa dihapus setelah cutover.

### 12.4 Deploy pertama

```bash
gh workflow run deploy.yml --ref main
gh run watch
```

Atau push ke `main`. Cek hasilnya:

```bash
curl -sI https://indraas.dev | head -1                          # HTTP/2 200
curl -sI https://www.indraas.dev | grep -i '^location'          # https://indraas.dev/
curl -s https://indraas.dev/sitemap-index.xml | grep -o 'https://indraas.dev[^<]*' | head -3
```

Di VPS:

```bash
ls -la /srv/indraas.dev/site
docker compose -f /opt/stack/edge/compose.yaml logs --tail 20
```

Buka website di browser, klik beberapa halaman dan postingan blog, lalu cek halaman 404. Setelah deploy pertama berhasil, hapus private key di Mac: `rm ~/.ssh/deploy_indraas_dev`.

---

## 13. Cutover: redirect domain lama dan matikan home server

Lakukan setelah `indraas.dev` terbukti berjalan normal, idealnya setelah beberapa hari.

### 13.1 Redirect `indraarianggi.xyz` → `indraas.dev` di edge Cloudflare

Redirect dilakukan oleh Cloudflare, bukan server. Domain lama tetap berfungsi walaupun home server sudah mati, dan VPS tidak perlu tahu apa-apa soal domain lama.

**Langkah 1: ganti record DNS domain lama.** Di zone `indraarianggi.xyz` → **DNS → Records**:

1. Hapus CNAME `@`, `www`, `*`, dan `ssh` yang menunjuk ke `<UUID-fairy-vearth>.cfargotunnel.com`.
2. Tambahkan record "dummy" yang **Proxied**, supaya request tetap sampai ke edge Cloudflare dan Redirect Rule bisa berjalan:

   | Type | Name | Content | Proxy |
   |---|---|---|---|
   | `AAAA` | `@` | `100::` | Proxied |
   | `AAAA` | `www` | `100::` | Proxied |

   `100::` adalah alamat *discard* IPv6. Request tidak pernah benar-benar dikirim ke sana, karena Cloudflare menjawab dengan redirect lebih dulu.

**Langkah 2: buat Redirect Rule.** Zone `indraarianggi.xyz` → **Rules → Redirect Rules → Create rule** (Single Redirect):

| Kolom | Nilai |
|---|---|
| Rule name | `Move to indraas.dev` |
| When incoming requests match | Custom filter expression: `(http.host eq "indraarianggi.xyz") or (http.host eq "www.indraarianggi.xyz")` |
| Then, type | **Dynamic** |
| Expression | `concat("https://indraas.dev", http.request.uri.path)` |
| Status code | **301** |
| Preserve query string | on |

Jika dulu ada project lain di subdomain `indraarianggi.xyz` yang ikut pindah dengan nama subdomain yang sama, tambahkan record `AAAA * 100::` (Proxied) dan rule kedua dengan filter `(http.host wildcard "*.indraarianggi.xyz")` dan expression `wildcard_replace(http.request.full_uri, "https://*.indraarianggi.xyz/*", "https://${1}.indraas.dev/${2}")`.

**Langkah 3: tes.**

```bash
curl -sI https://indraarianggi.xyz/blog/notes-on-micro-frontends | grep -iE '^(HTTP|location)'
# HTTP/2 301
# location: https://indraas.dev/blog/notes-on-micro-frontends
curl -sI 'https://www.indraarianggi.xyz/?ref=x' | grep -i '^location'
# location: https://indraas.dev/?ref=x
```

### 13.2 Beri tahu mesin pencari

1. [Google Search Console](https://search.google.com/search-console): tambahkan property `indraas.dev` (verifikasi lewat DNS TXT, mudah karena DNS di Cloudflare) dan submit `https://indraas.dev/sitemap-index.xml`.
2. Di property lama `indraarianggi.xyz` → **Settings → Change of address** → pilih `indraas.dev`. Fitur ini butuh redirect 301 yang sudah aktif dan kedua property terverifikasi.
3. Lakukan hal serupa di Bing Webmaster Tools jika dipakai.
4. Perbarui link di profil GitHub, LinkedIn, CV, dan bio media sosial.

**Jangan biarkan `indraarianggi.xyz` kedaluwarsa**, setidaknya 1 sampai 2 tahun. Redirect 301 hanya bekerja selama domainnya masih milik Anda, dan domain kedaluwarsa bisa dibeli orang lain beserta semua backlink-nya.

### 13.3 Pindahkan project lain dari home server (jika ada)

| Jenis | Cara pindah |
|---|---|
| Situs statis | Ikuti §11 dengan direktori dan key baru, ganti variabel dan secret di repo itu, lalu deploy. Tidak ada data yang perlu dipindah |
| Aplikasi dinamis | Salin folder app: `rsync -a <admin>@fairy-vearth:/opt/stack/apps/<app>/ /opt/stack/apps/<app>/` (lewat Tailscale). Lalu ikuti §14 |
| Database | Di home server: `docker exec postgres pg_dump -U postgres -Fc <db> > <db>.dump`. Salin ke VPS. Buat role dan DB (§15), lalu `docker exec -i postgres pg_restore -U postgres -d <db> --no-owner --role=<db> < <db>.dump` |

Cara lain: restore dari backup restic home server, sekaligus menguji bahwa backup itu benar-benar bisa dipulihkan.

### 13.4 Matikan home server

Setelah redirect jalan dan tidak ada project yang tersisa di home server:

```bash
# di home server
sudo systemctl disable --now cloudflared
cloudflared tunnel cleanup fairy-vearth
cloudflared tunnel delete fairy-vearth
```

Lalu di dashboard Cloudflare:

- [ ] Zero Trust → Applications: hapus aplikasi Access untuk `ssh.indraarianggi.xyz`.
- [ ] Service Tokens: hapus token yang tidak dipakai lagi (jangan hapus token yang dipakai ulang di §10.1).
- [ ] DNS `indraarianggi.xyz`: pastikan hanya tersisa record `100::` dan record lain yang memang diperlukan (MX, TXT verifikasi).
- [ ] Web Analytics: hapus site `indraarianggi.xyz`.

Di GitHub, tidak ada yang perlu dihapus, karena secret lama sudah ditimpa di §12.1. Di Tailscale, hapus device `fairy-vearth` jika laptopnya tidak dipakai lagi.

Simpan backup terakhir home server, atau biarkan laptopnya mati tanpa diformat selama beberapa minggu, sebagai pegangan jika ternyata ada data yang terlupa.

---

## 14. Pola B: aplikasi dinamis (container)

Untuk aplikasi dengan proses berjalan, misalnya Next.js SSR atau API Express/Fastify/Go/Python. GitHub Actions membangun image, push ke GHCR, lalu memanggil VPS lewat tunnel untuk menarik image dan me-restart container. VPS tidak pernah membangun apa pun.

### 14.1 Kontrak aplikasi

- `Dockerfile` multi-stage, image kecil, berjalan sebagai user non-root.
- Seluruh konfigurasi dari environment variable.
- Endpoint health, misalnya `GET /health` → `200`.
- Mendengarkan di `0.0.0.0:<port>` di dalam container.
- Image dibangun untuk `linux/amd64` (cek arsitektur VPS dengan `uname -m`; jika `aarch64`, pakai `linux/arm64`).

### 14.2 Compose aplikasi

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
    mem_limit: 512m                 # lihat anggaran di §1
    cpus: 1.0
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
install -d -m 0755 /opt/stack/apps/todo
install -m 0600 /dev/null /opt/stack/apps/todo/.env
```

Blok Caddy, `/opt/stack/edge/caddy/sites/todo.caddy`:

```caddyfile
http://todo.indraas.dev {
	import app todo-web:3000
}
```

Image GHCR untuk repo publik paling sederhana dibuat publik juga. Jika private, login sekali sebagai root dengan PAT (classic) yang hanya punya scope `read:packages`: `sudo docker login ghcr.io -u indraarianggi`.

### 14.3 Script redeploy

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

```bash
sudoedit /usr/local/bin/redeploy                   # tempel script di atas
sudo chmod 0755 /usr/local/bin/redeploy

echo 'deploy ALL=(root) NOPASSWD: /usr/local/bin/redeploy' | sudo tee /etc/sudoers.d/deploy
sudo chmod 0440 /etc/sudoers.d/deploy
sudo visudo -c
```

Script ini hanya bisa me-redeploy aplikasi yang ada di `/opt/stack/apps/`, bukan `edge`, `postgres`, atau `hermes`.

Baris `authorized_keys` untuk key repo `todo`:

```text
command="sudo /usr/local/bin/redeploy todo",no-agent-forwarding,no-port-forwarding,no-pty,no-user-rc,no-X11-forwarding ssh-ed25519 AAAA... deploy@todo
```

### 14.4 Workflow GitHub Actions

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
  DEPLOY_HOST: ${{ vars.DEPLOY_HOST || 'ssh.indraas.dev' }}
  CLOUDFLARED_VERSION: '2026.9.1'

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
          platforms: linux/amd64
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
          set -eu
          curl -fsSL --retry 3 -o /tmp/cloudflared \
            "https://github.com/cloudflare/cloudflared/releases/download/${CLOUDFLARED_VERSION}/cloudflared-linux-amd64"
          sudo install -m 0755 /tmp/cloudflared /usr/local/bin/cloudflared

      - name: Configure SSH
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          DEPLOY_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          set -eu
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

Untuk setiap repo baru: buat service token baru dan tambahkan ke **Include** di policy `GitHub Actions deploy` milik aplikasi `Deploy SSH (VPS)` (§10.2). `DEPLOY_KNOWN_HOSTS` sama untuk semua repo, karena VPS-nya sama.

**Rollback**: re-run workflow dari commit lama. Untuk rollback darurat dari VPS, ganti `image:` ke tag `:<sha>` lama, lalu `docker compose up -d`.

---

## 15. Database bersama

Satu Postgres untuk semua project, dengan database dan role terpisah per aplikasi.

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
      # Postgres 18+ menyimpan data di bawah /var/lib/postgresql (bukan .../data).
      - pgdata:/var/lib/postgresql
    networks: [db]
    # Disetel untuk VPS 8 GB yang dipakai bersama banyak layanan.
    command:
      - postgres
      - -c
      - shared_buffers=256MB
      - -c
      - effective_cache_size=1GB
      - -c
      - work_mem=8MB
      - -c
      - max_connections=60
    mem_limit: 1g
    shm_size: 256mb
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

Database untuk aplikasi baru:

```bash
pw=$(openssl rand -hex 24)
docker exec -i postgres psql -U postgres <<SQL
CREATE ROLE todo LOGIN PASSWORD '$pw';
CREATE DATABASE todo OWNER todo;
REVOKE ALL ON DATABASE todo FROM PUBLIC;
SQL
echo "DATABASE_URL=postgres://todo:$pw@postgres:5432/todo" >> /opt/stack/apps/todo/.env
```

Postgres tidak mempublikasikan port. Untuk administrasi: `docker exec -it postgres psql -U postgres -d todo`. Untuk GUI dari Mac (TablePlus, DBeaver), pakai SSH tunnel lewat Tailscale ke container, atau sementara tambahkan `ports: ['127.0.0.1:5432:5432']` lalu `ssh -L 5432:127.0.0.1:5432 vps`.

Redis atau layanan bersama lain mengikuti pola yang sama: satu folder di `/opt/stack/`, network `db`, tanpa `ports`.

---

## 16. Hermes Agent

[Hermes Agent](https://github.com/NousResearch/hermes-agent) dari Nous Research adalah agent AI yang berjalan 24/7, terhubung ke LLM lewat API (OpenRouter, Anthropic, OpenAI, Nous Portal, dll.), dan bisa diajak bicara lewat Telegram, Discord, Slack, dan platform lain. Agent ini bisa **menjalankan perintah shell, membaca dan menulis file, serta membuka web**. Karena itu Hermes diperlakukan sebagai penghuni yang **paling tidak dipercaya** di VPS ini.

> Detail CLI Hermes berkembang cepat. Perintah di bawah mengikuti dokumentasi resmi per November 2026 ([docs](https://hermes-agent.nousresearch.com/docs/user-guide/docker), [`docker-compose.yml` resmi](https://github.com/NousResearch/hermes-agent/blob/main/docker-compose.yml)). Jika ada flag yang berbeda, ikuti dokumentasi terbaru.

### 16.1 Prinsip isolasi

| Keputusan | Alasan |
|---|---|
| Berjalan di **container sendiri**, bukan install native | Batas filesystem jelas: agent hanya melihat `/opt/data` miliknya. `mem_limit` membatasi pemakaian RAM |
| Terminal backend **`local` di dalam container** | Perintah agent berjalan di dalam container itu sendiri. Container adalah sandbox-nya |
| **Tidak pernah** me-mount `/var/run/docker.sock` | Socket Docker = akses root ke seluruh VPS. Backend `docker` milik Hermes butuh socket ini, jadi tidak dipakai di sini |
| Network `hermes` sendiri | Bisa keluar ke internet (API LLM, Telegram), tapi tidak bisa menjangkau Postgres, Caddy, atau aplikasi lain |
| Tanpa port yang dipublikasikan | Gateway Telegram memakai *polling* (koneksi keluar). API server dan dashboard dimatikan secara default |
| Allowlist user | Default Hermes menolak semua user yang belum di-allowlist atau di-pairing. Jangan pernah set `GATEWAY_ALLOW_ALL_USERS=true` |
| Limit belanja di provider LLM | Batasi kredit di OpenRouter atau atur spend limit di Anthropic/OpenAI. Agent yang terjebak loop bisa menghabiskan saldo dalam semalam |

Network `network_mode: host` di compose resmi **tidak** dipakai, karena mode itu membuat container berbagi network dengan host dan bisa menjangkau `localhost:8080`, `localhost:22`, dan semua layanan lain.

### 16.2 Compose

`/opt/stack/hermes/compose.yaml`:

```yaml
name: hermes

services:
  gateway:
    image: nousresearch/hermes-agent:latest
    container_name: hermes-gateway
    restart: unless-stopped
    command: ['gateway', 'run']
    environment:
      # Pemilik file di ./data. Nama variabel mengikuti docker-compose.yml resmi.
      HERMES_UID: ${HERMES_UID}
      HERMES_GID: ${HERMES_GID}
    volumes:
      - ./data:/opt/data
    networks: [hermes]
    mem_limit: 2g            # 3g-4g jika memakai browser tools (Chromium)
    cpus: 1.0                # sisakan satu core untuk layanan lain
    shm_size: 1g             # dibutuhkan Chromium untuk browser tools
    security_opt:
      - no-new-privileges:true

networks:
  hermes:
    external: true
```

`/opt/stack/hermes/.env` (dibaca otomatis oleh `docker compose` untuk mengisi `${...}`):

```bash
cd /opt/stack/hermes
printf 'HERMES_UID=%s\nHERMES_GID=%s\n' "$(id -u)" "$(id -g)" > .env
install -d -m 0700 data
```

File di `data/` dimiliki user admin, jadi bisa dibaca dan di-backup tanpa `sudo`. Jika container gagal start dengan error permission yang berkaitan dengan s6-overlay, hapus baris `no-new-privileges` dan laporkan di log perubahan Anda.

### 16.3 Setup pertama

```bash
cd /opt/stack/hermes
docker compose pull

# Wizard: pilih provider LLM, isi API key, pilih model.
docker compose run --rm gateway setup

# Wizard gateway: pilih Telegram, tempel bot token dari @BotFather.
docker compose run --rm gateway gateway setup
```

Semua hasil wizard tersimpan di `data/` (`config.yaml`, `.env` berisi API key, `auth.json`, `SOUL.md`, `memories/`, `skills/`, `sessions/`, `logs/`).

Kencangkan konfigurasi keamanan:

```bash
# Hanya akun Telegram Anda yang boleh bicara dengan agent.
# ID numerik bisa dilihat lewat @userinfobot di Telegram.
docker compose run --rm gateway config set TELEGRAM_ALLOWED_USERS <telegram-user-id>

# Minta persetujuan Anda sebelum perintah berisiko dijalankan.
# "smart" (default) memakai penilaian LLM; "manual" selalu bertanya.
docker compose run --rm gateway config set approvals.mode manual

docker compose run --rm gateway config check
docker compose run --rm gateway doctor

chmod 600 data/.env
```

Jalankan:

```bash
docker compose up -d
docker compose logs -f
```

Kirim pesan ke bot Telegram Anda. Jika memakai pairing DM, setujui kodenya:

```bash
docker compose exec gateway hermes pairing approve telegram <CODE>
docker compose exec gateway hermes pairing list
```

> **Jangan jalankan dua container gateway** yang memakai `data/` yang sama. Keduanya akan saling menimpa state.

### 16.4 Mengakses dashboard atau API (opsional)

Dashboard (port 9119) dan API server kompatibel OpenAI (port 8642, `API_SERVER_ENABLED=true` + `API_SERVER_KEY`) mati secara default. Biarkan mati sampai benar-benar dibutuhkan. Jika nanti dibutuhkan, ada dua cara yang aman:

| Cara | Kapan | Bagaimana |
|---|---|---|
| **SSH tunnel lewat Tailscale** (disarankan) | Hanya Anda yang mengakses | Publikasikan ke loopback host (`ports: ['127.0.0.1:9119:9119']`), lalu `ssh -L 9119:127.0.0.1:9119 vps` dan buka `http://localhost:9119` di Mac |
| **Subdomain + Cloudflare Access** | Perlu diakses dari HP atau aplikasi lain | Gabungkan service ke network `edge`, buat `sites/hermes.caddy` dengan `import app hermes-gateway:9119`, lalu buat Access application `hermes.indraas.dev` dengan policy **Allow** untuk email Anda saja |

Dashboard menolak bind ke alamat non-loopback tanpa autentikasi (`HERMES_DASHBOARD_BASIC_AUTH_USERNAME`/`_PASSWORD`). Itu perilaku yang benar, jadi tetap aktifkan basic auth walaupun sudah ada Cloudflare Access di depannya. Untuk API server, `API_SERVER_KEY` wajib diisi (`openssl rand -hex 32`).

### 16.5 Update dan perawatan

```bash
cd /opt/stack/hermes
docker compose pull && docker compose up -d       # `hermes update` tidak berlaku di image Docker
docker compose logs --tail 100
ls data/logs/
```

- Lakukan update **bulanan**, atau lebih sering jika ada rilis keamanan.
- Tinjau `data/memories/` dan `data/skills/` sesekali. Agent menulis ke sana sendiri.
- `data/` sudah termasuk backup `/opt/stack` (§17), dan isinya terenkripsi oleh restic, termasuk API key.
- Untuk mencabut akses darurat: `docker compose stop`, lalu rotasi API key di provider LLM dan token bot di @BotFather.

---

## 17. Backup

| Yang di-backup | Kenapa |
|---|---|
| `/opt/stack` | Semua config, `.env`, secrets, `data/` aplikasi, dan state Hermes |
| Dump Postgres | File data Postgres yang sedang berjalan tidak konsisten jika disalin mentah |
| `/etc/cloudflared`, `/home/deploy/.ssh`, `/usr/local/bin`, `/etc/sudoers.d` | Kecil, dan merepotkan jika harus dibuat ulang |

Yang **tidak** di-backup: `/srv` (CI bisa membangunnya ulang) dan image Docker (ada di GHCR/Docker Hub).

Dua lapis:

1. **Snapshot provider** (§2): memulihkan seluruh VPS dalam beberapa menit, tapi tersimpan di provider yang sama.
2. **restic ke Cloudflare R2 atau Backblaze B2**: terenkripsi, terdeduplikasi, dan berada di luar provider VPS.

```bash
sudo apt install -y restic
```

`/etc/restic.env` (mode `0600`, owner root):

```bash
RESTIC_REPOSITORY=s3:https://<account-id>.r2.cloudflarestorage.com/indraas-vps-backup
RESTIC_PASSWORD_FILE=/etc/restic.password
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
```

```bash
sudo chmod 600 /etc/restic.env
sudo sh -c 'openssl rand -base64 32 > /etc/restic.password && chmod 600 /etc/restic.password'
sudo sh -c 'set -a; . /etc/restic.env; restic init'
```

> Simpan isi `/etc/restic.password` di password manager. Tanpa password itu, backup tidak bisa dibuka, termasuk oleh Anda sendiri.

`/usr/local/bin/backup` (mode `0755`):

```bash
#!/usr/bin/env bash
set -euo pipefail
set -a; . /etc/restic.env; set +a

dump_dir=/var/backups/postgres
install -d -m 0700 "$dump_dir"
if docker ps --format '{{.Names}}' | grep -qx postgres; then
  docker exec postgres pg_dumpall -U postgres | gzip > "$dump_dir/all.sql.gz.tmp"
  mv "$dump_dir/all.sql.gz.tmp" "$dump_dir/all.sql.gz"
fi

restic backup \
  /opt/stack /var/backups/postgres \
  /etc/cloudflared /home/deploy/.ssh /usr/local/bin /etc/sudoers.d \
  --exclude-caches
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

# Heartbeat: healthchecks.io mengirim email jika ping ini tidak datang.
curl -fsS -m 10 --retry 5 "https://hc-ping.com/<uuid>" > /dev/null || true
```

`/etc/systemd/system/backup.service`:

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
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
sudo systemctl start backup.service && journalctl -u backup.service -n 50
```

**Uji restore sekarang**, bukan saat butuh:

```bash
sudo sh -c 'set -a; . /etc/restic.env; restic snapshots'
sudo sh -c 'set -a; . /etc/restic.env; restic restore latest --target /tmp/restore-test'
```

---

## 18. Monitoring dan perawatan

### Pemantauan

- **Uptime dari luar**: daftarkan `https://indraas.dev` dan setiap aplikasi di UptimeRobot atau Better Stack. Tambahkan juga `https://indraarianggi.xyz` dengan ekspektasi status 301, supaya redirect yang rusak ikut ketahuan.
- **Backup**: heartbeat healthchecks.io (§17).
- **Resource**: `htop`, `docker stats`, `ncdu`. Jika ingin dashboard, [Beszel](https://beszel.dev) cukup ringan. Grafik CPU/RAM di panel provider juga berguna.

### Cek resource

```bash
free -h
docker stats --no-stream --format 'table {{.Name}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.CPUPerc}}'

# Total mem_limit semua container, bandingkan dengan anggaran §1 (≤ 6,5 GB)
docker ps -q | xargs docker inspect -f '{{.Name}} {{.HostConfig.Memory}}' \
  | awk '{printf "%-28s %6.0f MiB\n", $1, $2/1048576; t+=$2} END {printf "%-28s %6.0f MiB\n", "TOTAL", t/1048576}'

uptime                                           # load average > 2 (jumlah vCPU) berarti CPU antre
journalctl -k --since '7 days ago' | grep -i 'out of memory'
docker inspect -f '{{.Name}} OOMKilled={{.State.OOMKilled}} restarts={{.RestartCount}}' $(docker ps -aq)
df -h / && docker system df
```

Container dengan `0 MiB` di daftar `mem_limit` belum punya limit.

### Audit port terbuka

Jalankan setelah menambah layanan baru. Daftar ini seharusnya hanya berisi alamat loopback (`127.0.0.1`, `[::1]`) dan IP Tailscale (`100.x.y.z`):

```bash
sudo ss -tulpn | grep -v -E '127\.0\.0\.|\[::1\]|100\.'
```

Baris selain `sshd` pada `0.0.0.0:22` adalah sesuatu yang perlu diselidiki. sshd boleh mendengarkan di `0.0.0.0`, karena UFW dan firewall provider sudah menutup port 22 dari luar.

### Perintah sehari-hari

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'
docker compose -f /opt/stack/edge/compose.yaml logs -f
docker compose -f /opt/stack/hermes/compose.yaml logs -f --tail 100
journalctl -u cloudflared -f
sudo journalctl -u ssh -n 20 --no-pager               # koneksi deploy
```

### Perawatan berkala

| Kapan | Apa |
|---|---|
| Otomatis harian | Security update OS, backup, `docker image prune` setiap redeploy |
| Bulanan | `docker compose pull && docker compose up -d` di `edge/`, `postgres/`, `hermes/`. `sudo apt upgrade` untuk Docker dan cloudflared |
| Per 6 bulan | Uji restore. Tinjau `authorized_keys`, service token, dan pemakaian API Hermes. Audit port |
| Sebulan sebelum token Access kedaluwarsa | **Refresh** service token di Zero Trust |
| Upgrade versi mayor Postgres | `pg_dumpall`, ganti tag image, restore. Jangan sekadar mengganti tag |
| Tahunan | Perpanjang `indraas.dev` dan `indraarianggi.xyz` (aktifkan auto-renew) |

---

## 19. Checklist menambah project baru

**Situs statis** (`<nama>.indraas.dev`):

- [ ] `sudo install -d -m 0755 -o deploy -g deploy /srv/<nama>.indraas.dev /srv/<nama>.indraas.dev/site`
- [ ] Buat key baru, tambah baris `rrsync -wo /srv/<nama>.indraas.dev/site` ke `authorized_keys`
- [ ] `sites/<nama>.caddy` dengan `import static ...`, lalu validate dan reload Caddy
- [ ] Service token baru, tambahkan ke policy `Deploy SSH (VPS)`
- [ ] Secrets dan variables di repo, salin workflow, push
- [ ] Daftarkan di monitor uptime

**Aplikasi dinamis**:

- [ ] Repo punya `Dockerfile`, endpoint health, konfigurasi lewat env
- [ ] `/opt/stack/apps/<nama>/compose.yaml` dan `.env` (mode `600`), dengan `mem_limit` yang masih muat di anggaran §1
- [ ] Database dan role di Postgres jika perlu
- [ ] Key baru, baris `sudo /usr/local/bin/redeploy <nama>` di `authorized_keys`
- [ ] `sites/<nama>.caddy` dengan `import app <nama>-web:<port>`, lalu validate dan reload Caddy
- [ ] Service token baru, secrets, workflow build + redeploy, push
- [ ] Daftarkan di monitor uptime

**Layanan AI atau agent lain** (seperti Hermes):

- [ ] Folder sendiri di `/opt/stack/<nama>/`, network sendiri, tanpa `docker.sock`, tanpa network `db`
- [ ] `mem_limit` dan `cpus`
- [ ] Allowlist user dan limit belanja di provider LLM
- [ ] UI hanya lewat SSH tunnel atau Cloudflare Access (policy Allow untuk email Anda)

Yang **tidak** perlu disentuh: DNS, config cloudflared, firewall.

---

## 20. Troubleshooting

| Gejala | Kemungkinan penyebab | Cek |
|---|---|---|
| Halaman error Cloudflare **1033** | cloudflared tidak berjalan atau tidak tersambung | `systemctl status cloudflared`, `cloudflared tunnel info indraas-vps` |
| Halaman error Cloudflare **502** | Tunnel jalan, tapi Caddy mati | `curl -I -H 'Host: indraas.dev' http://127.0.0.1:8080/`, `docker ps` |
| Teks `Not found` polos | Hostname belum punya blok di Caddy, atau typo | `ls /opt/stack/edge/caddy/sites`, lalu reload Caddy |
| **502** dari Caddy untuk satu aplikasi | Container mati, unhealthy, atau tidak di network `edge` | `docker ps`, `docker inspect <container> --format '{{json .NetworkSettings.Networks}}'` |
| Situs statis 404 untuk semua halaman | `/srv/indraas.dev/site` kosong, atau path di Caddy salah | `ls /srv/indraas.dev/site` |
| `indraarianggi.xyz` error 522/523, bukan redirect | Record DNS dummy belum Proxied, atau Redirect Rule belum aktif | DNS zone lama: ikon awan oranye. Rules → Redirect Rules |
| Deploy CI: `Host key verification failed` | `DEPLOY_KNOWN_HOSTS` masih host key home server | Ulangi `ssh-keyscan` di VPS (§12.1) |
| Deploy CI: `Permission denied (publickey)` | `DEPLOY_SSH_KEY` masih key lama, atau baris `authorized_keys` salah | §11.2 |
| Deploy CI: macet atau `websocket: bad handshake` | Token belum ada di policy `Deploy SSH (VPS)`, atau action bukan Service Auth | Zero Trust → Applications |
| Deploy CI: `invalid rsync-command syntax or options` | Opsi rsync yang tidak diizinkan rrsync | *Transport constraints* di `deploy/README.md` |
| Step "Verify the live site" gagal | Caddy salah, atau Bot Fight Mode aktif di `indraas.dev` | §9.1 |
| `Permission denied (publickey)` saat login admin | Key admin belum pernah terpasang, tapi login password sudah dimatikan | §3.3, catatan "Jika sudah terlanjur terkunci" |
| Tidak bisa SSH sama sekali | Tailscale mati atau UFW salah | Web console provider → login `<admin>` → `sudo tailscale status`, `sudo ufw status` |
| Hermes tidak membalas di Telegram | User belum di-allowlist, API key salah, atau container OOM | `docker compose -f /opt/stack/hermes/compose.yaml logs --tail 100`, `docker inspect hermes-gateway -f '{{.State.OOMKilled}}'` |
| Port aplikasi terlihat dari internet | `ports` tanpa `127.0.0.1:` dan `daemon.json` belum punya `"ip"` | §6, audit port di §18 |
