# CrowdSec IPS Lab

Implementasi dan evaluasi [CrowdSec](https://www.crowdsec.net/) sebagai Intrusion Prevention System (IPS) untuk mendeteksi dan memblokir serangan brute force SSH serta web scanning, diuji pada lab virtual terisolasi (VirtualBox).

> Proyek tugas kuliah Keamanan Jaringan - Teknik Informatika, UHAMKA.
> Dikerjakan oleh [Fadwa Adly Difarry](https://github.com/Fad-J) dan Fika Azzaskia.

## Ringkasan

| | |
|---|---|
| **Defender** | Ubuntu Server 24.04.1 LTS (1 vCPU, 1GB RAM) - CrowdSec, OpenSSH, Apache2 |
| **Attacker** | Kali Linux 2026.2 (2GB RAM) - Hydra, Nmap, Nikto |
| **Jaringan** | VirtualBox NatNetwork, `10.0.2.x` |

Tanpa proteksi, password SSH berhasil ditebak dalam **287,98 detik** (301 percobaan). Dengan CrowdSec aktif, IP penyerang diblokir otomatis dalam **kurang dari 1 menit** (sekitar 17-24 percobaan) melalui scenario `ssh-slow-bf`, dan serangan gagal total.

## Daftar Isi

- [Arsitektur](#arsitektur)
- [Instalasi](#instalasi)
- [Catatan Penting: Whitelist IP Privat](#catatan-penting-whitelist-ip-privat)
- [Skenario Pengujian](#skenario-pengujian)
- [Hasil](#hasil)
- [Laporan Lengkap](#laporan-lengkap)

## Arsitektur

```
┌─────────────────────────┐        ┌─────────────────────────┐
│      VM Defender         │        │      VM Attacker         │
│  Ubuntu Server 24.04 LTS │◄──────►│      Kali Linux 2026.2    │
│  - CrowdSec v1.8.3       │  NAT   │  - Hydra v9.7             │
│  - firewall-bouncer      │ 10.0.2.x│  - Nmap 7.991             │
│  - OpenSSH + Apache2     │        │  - Nikto v2.6.1           │
└─────────────────────────┘        └─────────────────────────┘
```

## Instalasi

```bash
# install service dasar
sudo apt update && sudo apt install -y apache2 openssh-server curl
sudo systemctl enable --now ssh

# install CrowdSec + bouncer
curl -s https://install.crowdsec.net | sudo sh
sudo apt install -y crowdsec crowdsec-firewall-bouncer-nftables

# install collection & scenario
sudo cscli collections install crowdsecurity/apache2 crowdsecurity/base-http-scenarios crowdsecurity/sshd
sudo cscli scenarios install crowdsecurity/ssh-bf

# acquisition log Apache
sudo tee /etc/crowdsec/acquis.d/apache.yaml <<'EOF'
filenames:
  - /var/log/apache2/*.log
labels:
  type: apache2
EOF

sudo systemctl restart crowdsec
```

Verifikasi:

```bash
sudo cscli collections list
sudo cscli bouncers list
```

![Verifikasi collections](screenshots/01-collections-list.png)
![Verifikasi bouncer aktif](screenshots/02-bouncers-list.png)

## Catatan Penting: Whitelist IP Privat

Konfigurasi default CrowdSec mem-whitelist seluruh rentang IP privat (`10.x.x.x`, `192.168.x.x`, dst.) sebagai *trusted*. Pada topologi NAT VirtualBox yang seluruhnya memakai IP privat, ini membuat serangan dari VM attacker **tidak pernah dievaluasi** oleh scenario manapun.

Fix:

```bash
sudo rm /etc/crowdsec/parsers/s02-enrich/whitelists.yaml
sudo systemctl restart crowdsec
```

Berlaku untuk siapa pun yang menguji CrowdSec di jaringan privat/lab (NAT, home lab, dsb).

## Skenario Pengujian

| Skenario | Deskripsi |
|---|---|
| 0 - Baseline | Serangan Hydra tanpa proteksi aktif |
| 1 - SSH Brute Force | Serangan Hydra diulang dengan CrowdSec aktif |
| 2 - Web Scanning | Nmap + Nikto terhadap port 80 |
| 3 - Unban | Pemulihan akses setelah decision dihapus |

```bash
# wordlist pengujian (Kali)
head -n 300 /usr/share/wordlists/rockyou.txt > pass.txt
echo <password> >> pass.txt

# serangan SSH brute force
time hydra -l victim -P pass.txt ssh://<IP_DEFENDER> -t 4 -V

# web scanning
nmap -sV --script http-enum <IP_DEFENDER>
nikto -h http://<IP_DEFENDER>
```

## Hasil

### Baseline (tanpa proteksi)

Password ditemukan dalam 287,98 detik, 301 percobaan tanpa hambatan.

![Baseline attack](screenshots/03-baseline-attack.png)

### SSH Brute Force + CrowdSec

CrowdSec mendeteksi pola serangan melalui scenario `ssh-slow-bf` dan menerbitkan decision ban.

![CrowdSec ban](screenshots/04-crowdsec-ban.png)

Hydra gagal total menyelesaikan target (`0 of 1 target completed`):

![Hydra blocked](screenshots/05-hydra-blocked.png)

### Web Scanning

Nmap memicu ban sebelum Nikto sempat terhubung.

![Nmap Nikto blocked](screenshots/06-nmap-nikto-blocked.png)

### Unban & Pemulihan

```bash
sudo cscli decisions delete --ip <IP_ATTACKER>
```

![Unban recovery](screenshots/07-unban-recovery.png)

### Perbandingan

| Metrik | Tanpa CrowdSec | Dengan CrowdSec |
|---|---|---|
| Password ditemukan? | Ya | Tidak |
| Hasil akhir Hydra | 1 of 1 target completed | 0 of 1 target completed |
| Percobaan sebelum ban | - | ~17-24 dari 301 |
| Durasi ban default | - | 3 jam 57 menit |
| Penggunaan RAM | - | ~22% dari 2GB |

## Laporan Lengkap

Laporan format jurnal ilmiah (lebih detail, termasuk landasan teori dan daftar pustaka) tersedia di [`docs/Laporan_CrowdSec_IPS_TEKNOKA.docx`](docs/Laporan_CrowdSec_IPS_TEKNOKA.docx).

## Disclaimer

Pengujian dilakukan sepenuhnya pada lab virtual terisolasi (private network), tidak menyerang sistem/jaringan milik pihak lain. Kredensial pada contoh di atas adalah placeholder untuk keperluan dokumentasi.
