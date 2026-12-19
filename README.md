# Simulasi SKD — Sesi Belajar (TWK · TIU · TKP)

Aplikasi web statis satu file (`index.html`) untuk latihan SKD CPNS tanpa timer,
dengan tampilan semirip CAT BKN: satu soal per layar, pilihan A–E, grid nomor
soal, tanda ragu-ragu, tombol Finish, lalu skor per bagian beserta pembahasan
semua jawaban yang salah/kurang optimal dan "cara tercepat" per pola soal.

Isi: 220 soal latihan original (TWK 60, TIU 70, TKP 90) dengan mode
Semua / TWK saja / TIU saja / TKP saja. Ada dua profil belajar —
**Jacob** dan **Istri** — yang dipilih di layar awal; jawaban, tanda
ragu-ragu, penanda bantuan ?, dan hasil masing-masing profil tersimpan
terpisah di localStorage perangkat, jadi bergantian di HP/browser yang
sama tidak tercampur. Progres dari versi sebelumnya (satu profil)
otomatis menjadi milik profil Jacob saat pertama kali dibuka.

> Soal-soal ini adalah latihan original berbasis pola kisi-kisi resmi
> KepmenPANRB Nomor 674 Tahun 2026 dan laporan peserta SKD 2023–2025.
> Bukan bocoran dan bukan soal asli BKN.

## Password halaman

Versi ini membuka layar password sebelum simulasi dapat digunakan. Password
tidak ditulis di README ini. Centang **Ingat perangkat ini** agar browser yang
sama tidak meminta password lagi; tombol **Kunci** di bagian atas akan
mengunci kembali halaman pada perangkat tersebut.

Catatan: ini pengaman sederhana di sisi browser untuk menghalangi orang yang
membuka link secara tidak sengaja/iseng. Ini bukan pengaman server, jadi jangan
menaruh data pribadi rahasia di file atau repository ini.

## Cara upload ke GitHub Pages

1. Buat repository baru di GitHub (misalnya `simulasi-skd`), boleh publik.
2. Upload file `index.html` (dan `README.md` ini) ke repository tersebut —
   lewat tombol **Add file → Upload files**, atau `git push` seperti biasa.
3. Buka **Settings → Pages** di repository.
4. Pada **Build and deployment**, pilih **Deploy from a branch**,
   branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit, situs akan tersedia di
   `https://<username>.github.io/simulasi-skd/`.

Tidak ada dependensi eksternal dan tidak perlu proses build: cukup file
`index.html` ini saja. File yang sama juga bisa dibuka langsung dari
komputer/HP (klik dua kali) tanpa internet.

## Fitur belajar

- Layar awal memilih profil dulu (**Jacob** atau **Istri**, lengkap dengan
  ringkasan progres masing-masing), lalu memilih bagian: **TWK (60 soal)**,
  **TIU (70 soal)**, atau **TKP (90 soal)**; mode **Semua (220 soal)**
  tersedia sebagai pilihan tambahan. Profil yang sedang aktif selalu
  terlihat di bagian atas layar, di layar soal, dan di judul hasil.
  Progres tiap bagian tersimpan terpisah per profil, jadi satu bagian bisa
  diulang terus (tombol "Ulang bagian ini") tanpa menghapus progres bagian
  lain maupun profil satunya; tombol hapus progres pun hanya menghapus
  profil yang sedang aktif.
- Tombol **? Bantuan cara menjawab** di setiap soal membuka panel
  "Cara termudah menentukan jawaban": langkah pola soalnya dulu, lalu tombol
  "Lihat jawaban & pembahasan" bila masih belum yakin. Soal yang pernah dibuka
  bantuannya ditandai ikon **?** di grid nomor, dan jumlahnya ditampilkan di
  halaman hasil beserta topiknya — pola itulah yang perlu diulang.
