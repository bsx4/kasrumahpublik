# Kas Rumah Tangga — versi GitHub, banyak pengguna

Aplikasi catatan keuangan rumah tangga yang bisa dipasang di HP, tetap jalan saat offline, dan bisa dipakai **banyak orang**:

- Setiap orang yang mendaftar mendapat **buku kas pribadi** sendiri. Data tidak bercampur dengan pengguna lain.
- Siapa pun bisa **mengundang pasangan** (atau anggota keluarga lain) ke bukunya lewat email. Setelah bergabung, mereka memakai satu buku kas yang sama dan tersinkron otomatis.

| File | Fungsi |
|---|---|
| `index.html` | Aplikasinya |
| `firebase-config.js` | **Diisi** dengan konfigurasi Firebase Anda |
| `firestore.rules` | Aturan keamanan. **Tempel apa adanya**, tidak perlu mengisi email |
| `sw.js`, `manifest.json`, `icon-*.png` | Agar bisa diinstal dan jalan offline |

Tanpa Firebase, aplikasi tetap jalan, tetapi datanya hanya ada di satu perangkat.

---

## 1. Buat proyek Firebase (sekali saja)

Langkah 1–3 sama dengan panduan sebelumnya: buat proyek, aktifkan login **Email/Password** dan **Google**, tambahkan domain `namaanda.github.io` di *Authorized domains*, lalu buat database **Firestore** (lokasi Jakarta, *production mode*).

## 2. Pasang aturan keamanan (berbeda dari versi sebelumnya)

1. Firestore Database → tab **Rules**.
2. Hapus semua isinya, lalu tempel seluruh isi `firestore.rules` **tanpa mengubah apa pun**.
3. Klik **Publish**.

Kalau Anda sebelumnya sudah memasang aturan lama (daftar dua email), **ganti dengan aturan ini**. Data lama di jalur `kas/` tidak lagi bisa dibuka. Pulihkan lewat **Pengaturan → Pulihkan dari teks** memakai cadangan JSON.

Aturan ini menjamin:
- Buku kas hanya bisa dibaca dan ditulis oleh **anggotanya**.
- Orang yang diundang hanya bisa **menambahkan dirinya sendiri** sebagai anggota, tidak bisa mengubah hal lain.
- Hanya pemilik yang bisa mengeluarkan anggota. Anggota biasa hanya bisa keluar sendiri.
- Hanya email yang **sudah terverifikasi** yang diterima.

## 3. Isi `firebase-config.js`

Project settings → Your apps → Web app → salin enam nilai konfigurasi ke `firebase-config.js`.

## 4. Unggah ke GitHub Pages

Buat repositori **Public**, unggah semua file (termasuk `firebase-config.js` yang sudah diisi), lalu Settings → Pages → Branch `main` / `(root)` → Save. Alamatnya: `https://namaanda.github.io/nama-repositori/`.

---

## Cara memakai

**Pengguna baru (siapa pun)**
1. Buka alamat aplikasi di Chrome, lalu ketuk **Masuk / daftar**.
2. Daftar dengan email + kata sandi (lalu verifikasi lewat email), atau pilih **Masuk dengan Google**.
3. Buku kas pribadi dibuat otomatis. Atur akun dan saldo awal di **Pengaturan**, lalu mulai mencatat. Pendaftaran pertama butuh internet.
4. Instal ke layar utama: menu ⋮ → **Instal aplikasi**.

**Mengundang pasangan**
1. Buka **Pengaturan → Buku kas & berbagi → + Undang pasangan**.
2. Isi email pasangan, yaitu email yang akan dipakainya untuk masuk.
3. Pasangan membuka aplikasi dan mendaftar atau masuk dengan email itu. Dialog **Undangan buku kas** muncul otomatis, lalu ia mengetuk **Terima**. Kalau dialognya tertutup, buka lagi dari Pengaturan.
4. Mulai saat itu, catatan keduanya tersinkron. Tiap transaksi menampilkan siapa yang mencatat.

**Mengelola anggota**
- Pemilik bisa **Keluarkan** anggota, **Batalkan** undangan, dan **Ubah nama** buku.
- Anggota bisa **Keluar dari buku ini**.
- Kalau satu orang punya lebih dari satu buku (misalnya milik sendiri dan milik pasangan), muncul pilihan **Buku yang sedang dibuka**.

**Keluar dari akun** menghapus salinan data di perangkat itu, jadi aman di HP bersama. Data tetap tersimpan di buku kas online.

---

## Yang perlu Anda ketahui sebagai pemilik proyek Firebase

- **Anda secara teknis bisa membuka data semua pengguna** lewat Firebase Console, karena semua buku kas ada di proyek Anda. Kalau aplikasi dibagikan ke orang lain, beri tahu mereka hal ini dan jaga akun Google pemilik proyek (aktifkan verifikasi 2 langkah).
- **Kuota gratis Firebase dipakai bersama semua pengguna.** Paket Spark gratis punya batas harian, sekitar 50.000 baca dan 20.000 tulis. Kalau terlampaui, aplikasi berhenti menyimpan sampai besok. Satu keluarga memakai jauh di bawah batas itu, tetapi untuk puluhan pengguna aktif pantau di Firebase Console → Usage.
- **Lupa kata sandi:** pengguna bisa memakai tautan atur ulang di dialog masuk.
- **Cadangan:** ingatkan pengguna untuk mengunduh cadangan di **Pengaturan** secara berkala.

## Mengubah file nanti

Edit atau unggah ulang filenya di GitHub, lalu tunggu 1–2 menit dan buka aplikasi dua kali di HP. Jangan menimpa `firebase-config.js` dengan versi kosong dari zip.
