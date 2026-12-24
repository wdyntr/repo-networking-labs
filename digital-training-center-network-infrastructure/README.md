
# Digital Training Center Network Infrastructure

Proyek simulasi pembangunan infrastruktur jaringan untuk sebuah **Digital Training Center** menggunakan **Cisco Packet Tracer**. Proyek ini berfokus pada perancangan jaringan menggunakan VLAN, Inter-VLAN Routing, layanan DHCP, DHCP Relay, IPv4/IPv6, jaringan wireless, Voice VLAN, serta layanan DNS dan HTTP untuk intranet internal.

## Gambaran Umum Proyek

Proyek ini mensimulasikan infrastruktur jaringan yang memiliki beberapa kebutuhan jaringan, yaitu:

- **Administration** – jaringan untuk perangkat administrator.
- **Computer Lab** – jaringan untuk komputer peserta pelatihan di laboratorium.
- **Wireless Network** – jaringan wireless untuk perangkat laptop.
- **Voice Network** – jaringan khusus untuk komunikasi IP Phone.
- **Server Network** – jaringan untuk layanan DHCP, DNS, dan HTTP.
- **Management Network** – jaringan untuk mengelola perangkat infrastruktur.
- **Native VLAN** – VLAN khusus untuk lalu lintas untagged pada koneksi trunk.
<!-- 
Setiap kebutuhan jaringan dipisahkan menggunakan VLAN dan subnet yang berbeda untuk mengurangi broadcast domain serta mempermudah pengelolaan jaringan. -->

## Topologi Jaringan

![Topologi Digital Training Center Network](./topology/topologi.png)

**Rancangan Jaringan:**

- Satu router sebagai perangkat layer 3 dan gateway antar-vlan.
- Dua switch sebagai perangkat layer 2.
- Dua server untuk network services dan intranet.
- Perangkat admin untuk administrasi jaringan.
- Komputer laboratorium untuk peserta pelatihan.
- Access point untuk koneksi wireless.
- Laptop sebagai wireless client.
- IP Phone untuk implementasi voice vlan.

**Koneksi Antarperangkat:**

- R1 g0/0/0 terhubung ke sw1 g0/1 menggunakan trunk.
- sw1 g0/2 terhubung ke sw2 g0/1 menggunakan trunk.
- sw1 terhubung dengan perangkat admin dan server.
- sw2 terhubung dengan perangkat lab, wireless, dan voice.

## Rencana Pengalamatan IP

Blok jaringan IPv4 yang tersedia:

`192.168.50.0/24`

Jaringan dibagi menggunakan metode **Variable Length Subnet Masking (VLSM)** berdasarkan kebutuhan jumlah host pada masing-masing vlan.

| VLAN | Fungsi | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 20 | Lab | 192.168.50.0/26 | 255.255.255.192 | 192.168.50.1 |
| 30 | WLAN | 192.168.50.64/26 | 255.255.255.192 | 192.168.50.65 |
| 10 | Admin | 192.168.50.128/27 | 255.255.255.224 | 192.168.50.129 |
| 40 | Voice | 192.168.50.160/28 | 255.255.255.240 | 192.168.50.161 |
| 50 | Server | 192.168.50.176/28 | 255.255.255.240 | 192.168.50.177 |
| 99 | Management | 192.168.50.192/29 | 255.255.255.248 | 192.168.50.193 |
| 999 | Native | Tidak menggunakan IP | - | - |

### IPv6 Addressing

Selain IPv4, setiap VLAN yang memiliki gateway Layer 3 juga dikonfigurasi menggunakan IPv6.

| VLAN | IPv6 Network | Default Gateway |
|---|---|---|
| 10 | 2001:DB8:ACAD:10::/64 | 2001:DB8:ACAD:10::1 |
| 20 | 2001:DB8:ACAD:20::/64 | 2001:DB8:ACAD:20::1 |
| 30 | 2001:DB8:ACAD:30::/64 | 2001:DB8:ACAD:30::1 |
| 40 | 2001:DB8:ACAD:40::/64 | 2001:DB8:ACAD:40::1 |
| 50 | 2001:DB8:ACAD:50::/64 | 2001:DB8:ACAD:50::1 |
| 99 | 2001:DB8:ACAD:99::/64 | 2001:DB8:ACAD:99::1 |

Router dikonfigurasi menggunakan `ipv6 unicast-routing` agar dapat meneruskan paket IPv6 antarjaringan.

## Device Addressing

Berikut alamat IP perangkat utama yang digunakan dalam implementasi.

| Perangkat | VLAN | IP Address | Metode |
|---|---|---|---|
| Admin PC | 10 | 192.168.50.130 | Static |
| Admin Laptop | 10 | 192.168.50.131 | Static |
| server-dhcp-dns | 50 | 192.168.50.178 | Static |
| server intranet | 50 | 192.168.50.179 | Static |
| sw1 management | 99 | 192.168.50.194 | Static |
| sw2 management | 99 | 192.168.50.195 | Static |
| Lab client | 20 | 192.168.50.2 dan seterusnya | DHCP |
| Wireless client | 30 | 192.168.50.66 dan seterusnya | DHCP |
| IP Phone | 40 | 192.168.50.162 | DHCP |

**Note:** Alamat DHCP pada tabel merupakan contoh alamat yang diperoleh perangkat selama pengujian. Alamat device dapat berbeda sesuai proses pemberian oleh DHCP Server.

## Fitur yang Diimplementasikan

### 1. Konfigurasi VLAN

- Membuat VLAN 10 (ADMIN), VLAN 20 (LAB), VLAN 30 (WLAN), VLAN 40 (VOICE), VLAN 50 (SERVER), VLAN 99 (MANAGEMENT), dan VLAN 999 (NATIVE).
- Menetapkan access port sesuai fungsi perangkat.
- Memisahkan jaringan berdasarkan kebutuhan operasional digital training center.
- Menggunakan VLAN 999 sebagai native VLAN pada koneksi trunk.

### 2. Konfigurasi Trunk 802.1Q

- Mengonfigurasi trunk antara R1 dan sw1.
- Mengonfigurasi trunk antara sw1 dan sw2.
- Mengatur native VLAN 999.
- Membatasi VLAN yang diperbolehkan melewati setiap trunk menggunakan `switchport trunk allowed vlan`.

### 3. Inter-VLAN Routing

- Mengimplementasikan metode Router-on-a-Stick.
- Membuat subinterface pada router untuk setiap VLAN.
- Mengonfigurasi alamat gateway IPv4 dan IPv6 pada masing-masing subinterface.
- Memungkinkan komunikasi antarperangkat dari VLAN yang berbeda.

### 4. Konfigurasi DHCP Server dan DHCP Relay

- Menggunakan server-dhcp-dns (`192.168.50.178`) sebagai DHCP Server.
- Membuat empat DHCP Pool untuk VLAN admin, lab, wlan, dan voice.
- Mengonfigurasi DHCP Relay menggunakan perintah `ip helper-address` pada subinterface router.
- Meneruskan permintaan DHCP dari jaringan klien menuju server-dhcp-dns.
- Menggunakan DHCP excluded address untuk mengecualikan alamat gateway dan alamat khusus lain dari konfigurasi DHCP lokal router.

| DHCP Pool | Network | Default Gateway | Start IP |
|---|---|---|---|
| admin | 192.168.50.128/27 | 192.168.50.129 | 192.168.50.130 |
| lab | 192.168.50.0/26 | 192.168.50.1 | 192.168.50.2 |
| wlan | 192.168.50.64/26 | 192.168.50.65 | 192.168.50.66 |
| voice | 192.168.50.160/28 | 192.168.50.161 | 192.168.50.162 |

VLAN server dan management menggunakan alamat IP statis untuk perangkat infrastruktur.

### 5. Konfigurasi Wireless Network

- Menggunakan access point standalone yang terhubung ke sw2.
- Menetapkan port access point pada VLAN 30 (wlan).
- Menghubungkan laptop melalui jaringan wireless.
- Memperoleh alamat IPv4 secara otomatis melalui DHCP Server.
- Menguji konektivitas wireless client ke jaringan lainnya.

### 6. Implementasi Voice VLAN

- Menggunakan IP Phone.
- Mengonfigurasi port sw2 Fa0/2 dengan data VLAN 20 dan voice VLAN 40.
- Mengaktifkan spanning tree portFast pada port yang terhubung ke perangkat akhir.
- Menggunakan DHCP pool vlan 40 untuk memberikan alamat IP kepada IP Phone.
- Memverifikasi keberadaan IP Phone menggunakan CDP dan MAC Address Table.

### 7. Konfigurasi IPv6

- Mengaktifkan IPv6 routing pada router.
- Mengonfigurasi alamat IPv6 pada subinterface VLAN.
- Menggunakan prefix IPv6 `/64` untuk setiap VLAN.
- Memverifikasi komunikasi IPv6 dan neighbor discovery pada perangkat yang diuji.

### 8. Spanning Tree Protocol (STP)

- Menggunakan mode PVST (Per-VLAN Spanning Tree).
- Memverifikasi peran port dan status forwarding pada koneksi trunk.
- Memastikan jalur komunikasi antar-switch berjalan sesuai topologi.
- Menggunakan PortFast pada beberapa access port yang terhubung langsung ke perangkat akhir.

### 9. Manajemen Switch dan Router

- Mengonfigurasi SVI pada VLAN 99 untuk manajemen switch.
- Memberikan alamat IP management kepada sw1 (`192.168.50.194`) dan sw2 (`192.168.50.195`).
- Mengonfigurasi default gateway management ke `192.168.50.193`.
- Menggunakan SSH untuk mengakses perangkat jaringan dari jarak jauh.

### 10. Secure Remote Access Menggunakan SSH

- Membuat akun administrator lokal.
- Mengonfigurasi domain name `office.local`.
- Menghasilkan RSA key.
- Mengaktifkan SSH versi 2.
- Menggunakan `login local` untuk autentikasi akun lokal perangkat.
- Mengonfigurasi VTY line untuk akses SSH.

### 11. Pembatasan Akses SSH Menggunakan ACL

- Membuat standard access control list (ACL) pada router dan switch.
- Mengizinkan alamat admin device `192.168.50.130` dan `192.168.50.131`.
- Menggunakan `deny any` untuk menolak alamat IP lainnya.
- Menerapkan ACL pada VTY line yang dikonfigurasi.

### 12. Konfigurasi DNS dan Intranet Server

**server-dhcp-dns — DHCP dan DNS Server**

- Menggunakan alamat IP `192.168.50.178`.
- Mengaktifkan layanan dhcp dan dns.
- Menyediakan dhcp pool untuk empat VLAN.
- Membuat DNS A Record untuk domain internal:

| Name | Type | Address |
|---|---|---|
| intranet.office.local | A Record | 192.168.50.179 |

**Server Intranet / HTTP server**

- Menggunakan alamat IP `192.168.50.179`.
- Mengaktifkan layanan HTTP.
- Menyediakan halaman HTML internal digital training center.
- Menggunakan DNS server-dhcp-dns untuk resolusi nama domain.

Halaman intranet dapat diakses melalui:

`http://intranet.office.local`

atau secara langsung menggunakan:

`http://192.168.50.179`
<!-- 
## Verifikasi dan Pengujian

Pengujian dilakukan untuk memastikan setiap komponen jaringan dan layanan berfungsi sesuai rancangan.

| Pengujian | Hasil |
|---|---|
| Pembuatan dan pemisahan VLAN | Berhasil |
| Konfigurasi trunk 802.1Q | Berhasil |
| STP forwarding pada trunk | Berhasil |
| Pemberian IP melalui DHCP | Berhasil |
| DHCP Relay dari VLAN klien ke server-dhcp-dns | Berhasil |
| Komunikasi IPv4 antar-VLAN | Berhasil |
| IPv6 Neighbor Discovery dan konektivitas perangkat yang diuji | Berhasil |
| Koneksi wireless client | Berhasil |
| Pemberian IP DHCP kepada IP Phone | Berhasil |
| Pengenalan IP Phone melalui CDP | Berhasil |
| Ping ke IP Phone dari Admin PC | Berhasil |
| SSH dari Admin PC ke R1, sw1, dan sw2 | Berhasil |
| SSH non-admin ke R1 | Ditolak |
| Akses management switch | Berhasil |
| Resolusi domain intranet melalui DNS | Berhasil |
| Akses halaman HTTP menggunakan alamat IP | Berhasil |
| Akses halaman HTTP menggunakan domain internal | Berhasil | -->

## Tujuan Pembelajaran

Melalui proyek ini, saya mempraktikkan dan memperdalam:

- Merancang topologi jaringan untuk kebutuhan sebuah digital training center.
- Melakukan perencanaan alamat IP menggunakan vlsm.
- Memahami segmentasi jaringan menggunakan vlan.
- Mengonfigurasi trunking menggunakan standar IEEE 802.1Q.
- Mengimplementasikan inter-vlan routing menggunakan router-on-a-Stick.
- Mengonfigurasi DHCP server terpusat dan DHCP relay.
- Memahami implementasi jaringan IPv4 dan IPv6.
- Mengonfigurasi jaringan wireless menggunakan access point.
- Memahami penerapan voice vlan pada switch.
- Memahami cara kerja spanning tree protocol.
- Mengelola perangkat jaringan menggunakan SSH.
- Menerapkan ACL untuk membatasi akses administratif.
- Mengonfigurasi layanan DNS dan HTTP untuk intranet.
- Melakukan verifikasi dan troubleshooting dasar pada infrastruktur jaringan.
<!-- 
## Status Proyek

**Status: Selesai — Implementasi Inti**

Proyek simulasi Digital Training Center Network Infrastructure telah berhasil mengimplementasikan dan menguji komponen utama jaringan, meliputi segmentasi VLAN, Inter-VLAN Routing, DHCP Server terpusat, DHCP Relay, IPv4/IPv6, Wireless Network, Voice VLAN, SSH, ACL, STP, DNS, dan HTTP Intranet.

Seluruh implementasi dilakukan menggunakan Cisco Packet Tracer sebagai sarana pembelajaran dan simulasi konfigurasi infrastruktur jaringan. -->
