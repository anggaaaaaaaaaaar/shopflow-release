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

## Memasang

```sh
curl -fsSL https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/install.sh | sudo sh
```

Skrip ini mengunduh `checksums.txt` dan CLI `shopflow`, memeriksanya, memasang CLI di `/usr/local/bin/shopflow`, lalu menjalankan `shopflow install`. Perubahannya terbatas pada `/usr/local/bin/shopflow` dan `/opt/shopflow`; stack Docker lain di mesin tidak disentuh. Bacalah skripnya dulu kalau Anda ingin memastikan sendiri.

Installer menanyakan UID/GID kontainer, port dashboard (bawaan 8090), folder penyimpanan berkas, zona waktu, dan kata sandi admin. Rahasia disimpan sebagai berkas di `/opt/shopflow/secrets` dengan izin 0400, bukan di variabel lingkungan.

Setelah selesai, dashboard ada di `http://<alamat-server>:8090` dengan pengguna `admin`.

## Memverifikasi rilis

Setiap rilis membawa `checksums.txt` dan `checksums.txt.minisig`. Installer dan `shopflow update` memeriksa checksum setiap berkas yang diunduh. Untuk memeriksa sendiri:

```sh
curl -fsSLO https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/checksums.txt
curl -fsSLO https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/checksums.txt.minisig
curl -fsSLO https://github.com/anggaaaaaaaaaaar/shopflow-release/releases/latest/download/shopflow

minisign -Vm checksums.txt -P <kunci-publik>
sha256sum -c --ignore-missing checksums.txt
```

Checksum membuktikan berkas tidak rusak atau berubah. Tanda tangan minisign membuktikan siapa yang menerbitkannya. Kunci publik (baris kedua `minisign.pub`) akan dicantumkan di `install.sh`. Selama nilainya masih `REPLACE_WITH_MINISIGN_PUBLIC_KEY`, installer memberi peringatan dan hanya memeriksa checksum.

## Memperbarui

```sh
shopflow update --check   # hanya cek versi baru
shopflow update           # minta konfirmasi sebelum jalan
```

Urutannya: unduh dan verifikasi rilis, cadangkan database, tarik image baru, jalankan migrasi, lalu nyalakan ulang. Tidak ada pembaruan otomatis tanpa konfirmasi. Kalau migrasi gagal, konfigurasi lama dipertahankan dan Anda bisa kembali dengan:

```sh
shopflow rollback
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
| `shopflow uninstall [--purge]` | lepas ShopFlow; `--purge` juga menghapus database |

Panduan lengkapnya ada di dokumentasi operator di repo sumber.

## Isi repo ini

Repo ini tidak berisi kode. Tiap rilis berisi `install.sh`, `shopflow`, `image.txt`, `VERSION`, `checksums.txt` dan `checksums.txt.minisig`. Image Docker-nya ada di GHCR.
