# Small Office Network Infrastructure

Proyek simulasi infrastruktur jaringan small office yang dibangun menggunakan **Cisco Packet Tracer**. Proyek ini berfokus pada segmentasi jaringan menggunakan VLAN, Inter-VLAN Routing, konfigurasi DHCP, serta pengelolaan switch menggunakan SSH.
<!-- 
Tujuan utama proyek ini adalah memahami bagaimana berbagai komponen jaringan saling terhubung untuk membangun dan mengelola infrastruktur jaringan kantor kecil. -->

## Gambaran Umum Proyek

Proyek ini mensimulasikan infrastruktur jaringan sebuah perusahaan kecil yang terdiri dari empat departemen:

- Management
- Staff
- Guest
- Voice

Setiap departemen menggunakan VLAN dan subnet IP yang berbeda untuk menerapkan segmentasi jaringan.

## Topologi Jaringan

![Topologi Small Office Network](./topology/topology.png)

**Rancangan Jaringan:**
- Satu router.
- Satu switch.
- Empat end device yang mewakili masing-masing VLAN.
- Satu koneksi trunk antara router dan switch menggunakan standar IEEE 802.1Q.

## Rencana Pengalamatan IP

Blok jaringan yang tersedia:

`172.16.40.0/24`

Jaringan dibagi menggunakan metode Variable Length Subnet Masking (VLSM).

| VLAN | Departemen | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | Management | 172.16.40.128/27 | 255.255.255.224 | 172.16.40.129 |
| 20 | Staff | 172.16.40.0/25 | 255.255.255.128 | 172.16.40.1 |
| 30 | Guest | 172.16.40.160/27 | 255.255.255.224 | 172.16.40.161 |
| 40 | Voice | 172.16.40.192/28 | 255.255.255.240 | 172.16.40.193 |

## Device Addressing

| Perangkat | VLAN | IP Address | Metode |
|---|---|---|---|
| Admin PC | 10 | 172.16.40.131 | Static |
| Staff Laptop | 20 | 172.16.40.2 | DHCP |
| Guest PC | 30 | 172.16.40.162 | DHCP |
| Perangkat uji VLAN 40 | 40 | 172.16.40.194 | DHCP |
| Switch Management | 10 | 172.16.40.130 | Static |

**Catatan:** VLAN 40 dialokasikan untuk kebutuhan Voice. Pada implementasi saat ini, perangkat akhir yang digunakan masih berupa perangkat uji jaringan, bukan IP Phone atau implementasi VoIP.

## Fitur yang Diimplementasikan

### 1. Konfigurasi VLAN
- Membuat VLAN 10, 20, 30, dan 40.
- Menetapkan access port switch ke VLAN masing-masing.
- Memisahkan setiap departemen ke dalam broadcast domain yang berbeda.

### 2. Konfigurasi Trunk
- Mengonfigurasi koneksi trunk 802.1Q antara router dan switch.
- Mengizinkan VLAN 10, 20, 30, dan 40 melewati koneksi trunk.

### 3. Inter-VLAN Routing
- Mengimplementasikan metode Router-on-a-stick.
- Membuat subinterface pada router untuk setiap VLAN.
- Mengonfigurasi IP gateway masing-masing subnet.
- Memungkinkan komunikasi antarperangkat dari VLAN yang berbeda.

### 4. Konfigurasi DHCP
- Membuat DHCP Pool untuk setiap VLAN.
- Memberikan IP address secara otomatis kepada perangkat klien.
- Mengatur excluded address untuk gateway dan perangkat yang menggunakan IP khusus.

### 5. Manajemen Switch
- Mengonfigurasi Switch Virtual Interface (SVI) pada VLAN 10.
- Memberikan IP management `172.16.40.130` kepada switch.
- Mengonfigurasi default gateway untuk kebutuhan manajemen switch.

### 6. Manajemen Jarak Jauh Menggunakan SSH
- Membuat akun administrator lokal.
- Menghasilkan RSA key.
- Mengaktifkan SSH versi 2.
- Mengonfigurasi VTY line untuk akses SSH.
- Menggunakan `login local` untuk autentikasi berdasarkan akun lokal perangkat.

### 7. Pembatasan Akses SSH Menggunakan ACL
- Membuat Standard Access Control List (ACL).
- Mengizinkan akses SSH hanya dari Admin PC (`172.16.40.131`).
- Menolak akses SSH dari alamat IP lainnya.

## Verifikasi dan Pengujian

Pengujian berikut dilakukan untuk memastikan konfigurasi jaringan berjalan sesuai rancangan.

| Pengujian | Hasil |
|---|---|
| Pemberian IP address melalui DHCP | Berhasil |
| Ping dari PC ke default gateway | Berhasil |
| Komunikasi antar-VLAN | Berhasil |
| SSH dari Admin PC | Diizinkan |
| SSH dari perangkat VLAN lainnya | Ditolak |
| Akses ke management switch | Berhasil |

## Tujuan Pembelajaran

Melalui proyek ini, saya mempraktikkan:

- Memahami segmentasi jaringan menggunakan VLAN.
- Menerapkan VLSM untuk perencanaan alamat IP.
- Mengonfigurasi trunking menggunakan standar 802.1Q.
- Mengimplementasikan Router-on-a-stick.
- Mengonfigurasi layanan DHCP.
- Mengelola perangkat jaringan dari jarak jauh menggunakan SSH.
- Menerapkan ACL untuk membatasi akses administratif.
- Melakukan troubleshooting dasar pada jaringan.

## Status Proyek

**Status: Selesai — Implementasi Inti**

Proyek ini telah berhasil mengimplementasikan dan menguji konfigurasi dasar jaringan kantor kecil, termasuk VLAN, Inter-VLAN Routing, DHCP, serta manajemen switch menggunakan SSH dengan pembatasan akses berbasis ACL.

Pengembangan selanjutnya dapat mencakup Layer 3 Switching, IPv6, Wireless LAN, implementasi Voice VLAN menggunakan IP Phone, dan skenario troubleshooting tambahan.