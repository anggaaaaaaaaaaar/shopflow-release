# ShopFlow Release

Repo ini hanya berisi artefak rilis ShopFlow: `install.sh`, CLI `shopflow`, `checksums.txt` dan tanda tangannya. Kode sumbernya ada di repo terpisah yang privat. Pengguna cukup memakai halaman [Releases](https://github.com/anggaaaaaaaaaaar/shopflow-release/releases).

## Apa itu ShopFlow

ShopFlow adalah aplikasi self-hosted untuk mengelola produk marketplace dan mengunggahnya secara massal (bulk publishing). Anda menaruh gambar desain di sebuah folder, ShopFlow membuat produk dan listing dari nama berkasnya, lalu menjadwalkan penerbitan dalam batas harian yang Anda atur.

Beberapa hal yang sengaja dibuat begini:

- **Tanpa AI.** Judul, deskripsi, SKU, harga, dan jadwal dihasilkan dari template dan konfigurasi, jadi hasilnya sama setiap kali dijalankan.
- **Hanya API resmi.** Tidak ada browser automation dan tidak ada endpoint tak resmi.
- **Self-hosted.** Jalan di Docker Compose di mesin Anda sendiri. Data dan rahasia tetap di sana.
- **Modular monolith.** Satu aplikasi (FastAPI, PostgreSQL), bukan kumpulan microservice. Dashboard berbasis Jinja2 dan HTMX, berbahasa Indonesia, dan bot Telegram tersedia sebagai antarmuka tambahan.
- **Tidak ada yang terbit tanpa Anda.** Listing baru terbit setelah Anda memasukkannya ke antrean.

Untuk saat ini profil produk yang ada hanya kaos custom (T-shirt). Nama berkas gambar menentukan hasilnya: awalan `S_` membuat listing lengan pendek saja, `L_` lengan panjang saja, tanpa awalan membuat keduanya.

### Yang belum ada

Konektor Shopee yang sungguhan **belum ada**. Yang tersedia baru konektor mock untuk menguji alur kerja, dan hasilnya diberi label `mock`. Konektor Shopee baru bisa dibuat setelah akses Shopee Open Platform tersedia. Sampai itu terjadi, tidak ada yang dikirim ke Shopee.

Pemasangan di mesin bersih (VM atau mini PC) juga belum diuji penuh. Pengujian otomatisnya baru menjalankan stack dari file Compose hasil render dan installer terhadap Docker palsu.

## Kebutuhan sistem

- Linux dengan Docker Engine dan plugin Docker Compose (`docker compose`). Target pengembangannya Debian.
- Akses root (`sudo`) untuk menjalankan installer.
- `curl`.
- `minisign` (`apt install minisign`) bila Anda ingin memeriksa tanda tangan rilis. Installer akan meminta paket ini kalau kunci publik sudah dipasang di `install.sh`.
- Sumber daya kecil cukup: target pengembangannya mini PC dengan Core i5 generasi ke-6 dan RAM 8 GB.

Dashboard tidak boleh dibuka ke internet lewat router. Aksesnya lewat LAN atau Tailscale.

## Panduan: dari pemasangan sampai bot Telegram

Urutannya: pasang, masuk ke dashboard, buat bot di Telegram, daftarkan bot ke ShopFlow, uji. Semua perintah dijalankan di mini PC, lewat `ssh` atau langsung di terminalnya.

### 1. Siapkan mesin

- Linux (target pengembangannya Debian) dengan Docker Engine dan plugin `docker compose`. Cek dengan `docker compose version`. Installer tidak memasang Docker.
- `curl` dan akses `sudo`.
- `minisign` untuk memeriksa tanda tangan rilis: `sudo apt install minisign`. Installer menolak lanjut kalau paket ini tidak ada.
- Mini PC dan ponsel yang dipakai membuka dashboard harus berada di jaringan yang sama (LAN) atau terhubung lewat Tailscale.

### 2. Pasang

```sh
curl -fsSL https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/install.sh | sudo sh
```

Skrip ini mengunduh `checksums.txt`, tanda tangannya, dan CLI `shopflow`. Tanda tangan minisign diperiksa dengan kunci publik yang tertanam di `install.sh`, lalu checksum CLI dicocokkan. Kalau salah satunya gagal, pemasangan berhenti. Setelah lolos, CLI dipasang di `/usr/local/bin/shopflow` dan `shopflow install` berjalan. Perubahannya terbatas pada `/usr/local/bin/shopflow` dan `/opt/shopflow`; stack Docker lain di mesin tidak disentuh. Bacalah skripnya dulu kalau Anda ingin memastikan sendiri.

Installer bertanya satu per satu. Tekan Enter untuk memakai nilai bawaan:

| Pertanyaan | Bawaan |
|---|---|
| UID dan GID pengguna kontainer | 1000 dan 1000 |
| Port dashboard | 8090 |
| Folder penyimpanan berkas | `/var/lib/shopflow/files` |
| Zona waktu | `Asia/Jakarta` |
| Kata sandi admin (minimal 10 karakter, diminta dua kali) | tidak ada |

Kalau `/srv/nas` terdeteksi sebagai mount, installer menawarkan menyimpan berkas di `/srv/nas/shopflow`. Rahasia (kata sandi database, kunci sesi) dibuat otomatis dan disimpan sebagai berkas di `/opt/shopflow/secrets` dengan izin 0400, bukan di variabel lingkungan.

Kalau `docker pull` gagal dengan pesan `unauthorized`, image di GHCR masih privat. Minta akses atau token baca ke penjual, lalu login sekali: `echo TOKEN | sudo docker login ghcr.io -u <nama-pengguna-github> --password-stdin`, dan ulangi `shopflow install`.

Periksa hasilnya:

```sh
shopflow status
shopflow version
```

### 3. Buka dashboard dan atur dasar

1. Dari komputer atau ponsel di jaringan yang sama, buka `http://<alamat-mini-pc>:8090` (ganti 8090 bila Anda mengubah port). Alamat mini PC bisa dilihat dengan `hostname -I`.
2. Masuk dengan pengguna `admin` dan kata sandi yang tadi Anda buat. Lupa atau ingin mengganti: `sudo shopflow admin`.
3. Buka menu **Jadwal** dan atur batas daftar terbit per hari. Bawaannya 0, dan selama 0 tidak ada listing yang dijadwalkan terbit.

Jangan membuka port dashboard ke internet lewat router.

### 4. Buat bot di Telegram (BotFather)

Bot Telegram dipakai untuk memantau dan memerintah dari ponsel. Dashboard tetap berfungsi tanpa bot, jadi langkah ini opsional.

1. Di Telegram, cari **@BotFather**. Pastikan akunnya bercentang biru, lalu tekan **Start**.
2. Kirim `/newbot`.
3. BotFather meminta nama tampilan bot, misalnya `ShopFlow Toko Saya`. Nama ini boleh bebas.
4. BotFather meminta username bot. Harus unik, hanya huruf, angka, dan garis bawah, dan diakhiri `bot`, misalnya `tokosaya_shopflow_bot`.
5. BotFather membalas dengan token, bentuknya `123456789:AA...` (angka, titik dua, lalu deretan huruf dan angka). Salin token itu.

Perlakukan token seperti kata sandi. Siapa pun yang memegangnya bisa mengendalikan bot Anda. Jangan menempelkannya ke chat, tangkapan layar, issue GitHub, atau dokumen yang dibagikan. Kalau bocor, kirim `/revoke` ke BotFather untuk membuat token baru, lalu ulangi langkah 6.

### 5. Cari ID pengguna Telegram Anda

ShopFlow hanya melayani ID pengguna yang Anda daftarkan. ID ini berupa angka (misalnya `123456789`), bukan username. Bot ShopFlow sendiri tidak menampilkan ID Anda; orang di luar daftar hanya dijawab "Akses ditolak.".

Cara yang umum: kirim pesan ke bot pihak ketiga seperti **@userinfobot** dari akun Telegram Anda. Ia membalas dengan `Id` akun Anda. Ini bot milik orang lain, jadi pakai hanya untuk membaca ID, dan jangan kirim token ke sana.

Catat ID untuk setiap orang yang boleh memakai bot (misalnya Anda dan pasangan). Bot hanya menerima pesan di chat pribadi dengan bot. Pesan dari grup ditolak.

### 6. Daftarkan token dan ID ke ShopFlow

Token dan daftar ID dimasukkan lewat CLI, bukan lewat dashboard:

```sh
sudo shopflow telegram set-token
```

Perintah ini menanyakan dua hal:

1. `Token bot dari BotFather`. Tempel tokennya. Ketikan tidak tampil di layar.
2. `ID pengguna Telegram yang diizinkan (pisahkan dengan spasi)`. Contoh: `123456789 987654321`.

Token disimpan sebagai berkas rahasia di `/opt/shopflow/secrets/telegram_token`, daftar ID di `/opt/shopflow/.env` (`SHOPFLOW_TELEGRAM_ALLOWED_IDS`), lalu layanan dinyalakan ulang. Kalau selesai, muncul `Bot aktif.`. Daftar ID tidak boleh kosong; perintah ini menolak kalau Anda mengosongkannya, karena bot tanpa daftar tidak melayani siapa pun.

### Menambah atau menghapus pengguna Telegram

Bot mendukung banyak ID sekaligus. Perintah di bawah hanya mengubah daftar ID, tidak meminta token, dan menyalakan ulang layanan sendiri:

```sh
sudo shopflow telegram add-user 987654321 dewi   # alias (label) boleh dikosongkan
sudo shopflow telegram list-users                # tampilkan ID dan alias
sudo shopflow telegram remove-user dewi          # hapus lewat alias atau ID
```

- ID berupa angka (langkah 5). Alias diawali huruf, maksimal 32 karakter, hanya huruf, angka, titik, garis bawah, dan tanda hubung, dan tidak boleh kembar. Alias hanya label supaya Anda ingat siapa pemilik ID itu.
- Pengguna terakhir tidak bisa dihapus. Tambahkan penggantinya dulu.
- Orang yang baru ditambahkan harus membuka chat pribadi dengan bot dan menekan **Start**.

Perintah ini ada mulai v0.1.10. Cek versi terpasang dengan `shopflow version`, dan perbarui dengan `sudo shopflow update`. Di v0.1.9 atau yang lebih lama, jalankan ulang `sudo shopflow telegram set-token`, tempel token yang sama (dari BotFather: `/mybots`, pilih bot, **API Token**), lalu tulis daftar ID lengkap yang baru. Daftar itu menimpa yang lama.

### 7. Uji bot

Buka chat dengan bot Anda di Telegram (cari username dari langkah 4), tekan **Start**, lalu kirim:

| Pesan | Balasan yang diharapkan |
|---|---|
| `/start` | `ShopFlow siap.` beserta kondisi penyimpanan dan konektor. Saat ini konektornya `mock`. |
| `/status` | Terbit hari ini, ringkasan listing, kondisi penyimpanan, dan job gagal. |
| `/help` | Daftar perintah. |

Kalau bot menjawab `Akses ditolak.`, ID Anda belum ada di daftar atau salah ketik; ulangi langkah 6. Kalau bot diam sama sekali, periksa `shopflow status`, pastikan token ditempel utuh, dan lihat log:

```sh
sudo docker compose -p shopflow -f /opt/shopflow/compose.yml logs --tail 100
```

Perintah bot lainnya ada di [Memakai bot](#memakai-bot).

## Satu bot, satu mesin, banyak toko

- **Satu mesin, satu bot.** Token bot disimpan satu per pemasangan ShopFlow. Bot untuk mesin kedua harus dibuat sendiri lewat BotFather, dengan token berbeda. Jangan memakai satu token di dua mesin.
- **Satu mesin, satu pemilik.** Pemasangan dan lisensinya terikat ke satu mesin dan satu pemilik. Semua ID Telegram yang Anda daftarkan di langkah 6 bekerja atas nama pemilik yang sama.
- **Satu pemilik, beberapa toko.** Satu pemasangan bisa mengurus beberapa akun marketplace. Tiap toko punya katalog, jadwal, batas harian, harga, dan folder gambar sendiri. Toko ditambah lewat menu **Toko** di dashboard (isi nama, tekan **Tambah toko**). Edisi Gratis dibatasi satu toko; lebih dari satu toko membutuhkan lisensi Pro (`shopflow license status` menunjukkan batas yang berlaku).
- **Di bot.** `/stores` menampilkan daftar toko dan menandai yang sedang dipakai dengan `*`. `/store <nama-pendek>` memilih toko, misalnya `/store toko-b`. Pilihan disimpan per orang, jadi dua orang bisa bekerja di toko yang berbeda. Begitu toko lebih dari satu, setiap balasan menyebut nama tokonya.

## Memakai bot

| Perintah | Fungsi |
|---|---|
| `/status` | ringkasan antrean terbit dan kondisi sistem |
| `/batches` | 10 batch terakhir |
| `/batch <nama>` | rincian satu batch |
| `/process <nama>` | proses batch yang ada di `incoming` |
| `/publish <nama>` | antrekan listing berstatus Siap untuk terbit |
| `/retry <nama>` | ulangi pekerjaan yang gagal |
| `/settings` | lihat pengaturan; `/settings daily-limit <angka>` mengubah batas harian |
| `/storage` | kondisi penyimpanan |
| `/stores`, `/store <nama-pendek>` | daftar toko, pilih toko |
| `/license` | status lisensi |

Nama batch berbentuk `upload-TAHUNBULANTANGGAL-JAMMENITDETIK`, misalnya `upload-20261128-214500`. Bot hanya membaca perintah teks. Foto atau berkas yang dikirim ke bot tidak membuat batch; unggah gambar lewat dashboard (menu **Batch**) atau taruh langsung di folder `incoming`. Bot juga mengirim pemberitahuan sendiri: hasil pemrosesan batch, listing gagal terbit, ringkasan harian, penyimpanan bermasalah, dan cadangan gagal.

## Memverifikasi rilis

Setiap rilis membawa `checksums.txt` dan `checksums.txt.minisig`. Installer dan `shopflow update` memeriksa checksum setiap berkas yang diunduh. Untuk memeriksa sendiri:

```sh
curl -fsSLO https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/checksums.txt
curl -fsSLO https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/checksums.txt.minisig
curl -fsSLO https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/shopflow

minisign -Vm checksums.txt -P RWTkxc0KUP9KTa8sKVztSmrtn6Suzljpsb5SsQUiRBDN5DY35BFG0jAH
sha256sum -c --ignore-missing checksums.txt
```

Checksum membuktikan berkas tidak rusak atau berubah. Tanda tangan minisign membuktikan siapa yang menerbitkannya. Kunci publik di atas (id kunci `4D4AFF500ACDC5E4`) sama dengan nilai `MINISIGN_PUBKEY` di `install.sh`; cocokkan keduanya sebelum mempercayainya. Installer menyimpan kunci itu di `/opt/shopflow/minisign.pub`, dan `shopflow update` memakainya.

## Memperbarui

```sh
sudo shopflow update --check   # hanya cek versi baru
sudo shopflow update           # minta konfirmasi sebelum jalan
```

Urutannya: unduh dan verifikasi rilis, cadangkan database, tarik image baru, jalankan migrasi, lalu nyalakan ulang. Tidak ada pembaruan otomatis tanpa konfirmasi. Kalau migrasi gagal, konfigurasi lama dipertahankan dan Anda bisa kembali dengan:

```sh
sudo shopflow rollback
```

## Lisensi

Model komersialnya Free Core ditambah fitur berbayar. Saat ini semua fitur yang ada masih gratis lewat satu peta entitlement; pembagian fitur dan harga belum ditetapkan.

Lisensi terikat ke satu mesin dan diperiksa offline:

- Berkas lisensi ditandatangani (Ed25519) dan memuat ID lisensi, edisi, fitur, masa berlaku, serta data ikatan mesin.
- Aplikasi hanya membawa kunci publik. Kunci penandatangan tidak ada di aplikasi maupun repo ini.
- Tidak perlu koneksi internet untuk validasi, dan tidak ada kill switch.
- Lisensi kedaluwarsa, tidak valid, atau milik mesin lain berarti edisi Free. Data Anda tidak pernah dikunci.

Perintahnya: `shopflow license status`, `shopflow license fingerprint`, dan `shopflow license install <berkas>`. Kalau perangkat keras berubah, minta lisensi baru dengan fingerprint yang baru.

## Perintah sehari-hari

| Perintah | Fungsi |
|---|---|
| `shopflow status` | kondisi layanan |
| `shopflow version` | versi terpasang |
| `shopflow backup create\|list\|verify\|restore` | cadangan dan pemulihan |
| `shopflow storage set <folder>` | pindah folder penyimpanan |
| `shopflow telegram set-token` | pasang bot Telegram |
| `shopflow telegram add-user\|remove-user\|list-users` | kelola pengguna bot (mulai v0.1.10) |
| `shopflow uninstall [--purge]` | lepas ShopFlow; `--purge` juga menghapus database |

Panduan lengkapnya ada di dokumentasi operator di repo sumber.

## Isi repo ini

Repo ini tidak berisi kode. Tiap rilis berisi `install.sh`, `shopflow`, `image.txt`, `VERSION`, `checksums.txt` dan `checksums.txt.minisig`. Image Docker-nya ada di GHCR.
