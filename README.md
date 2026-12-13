# Tauladan Story: Dapur Ide Konten (versi GitHub Pages)

Halaman statis (index.html) yang di-host gratis di GitHub Pages.
Data (status tayang, favorit, jadwal, judul tambahan, naskah) disimpan sebagai satu file di repo GitHub PRIVAT milik kamu, jadi otomatis sama di semua perangkat.

## 1. Deploy situs

1. Buat repo baru di GitHub, nama bebas, misalnya `tauladan-story`, visibilitas Public.
2. Upload `index.html`, `.nojekyll`, dan `README.md` dari zip ini ke root repo.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: `main`, folder `/ (root)` > Save.
4. Tunggu 1-2 menit. Alamat situs: `https://NAMA-AKUN.github.io/tauladan-story/`.

## 2. Siapkan penyimpanan data (sekali saja)

1. Buat repo baru, misalnya `tauladan-data`, visibilitas **Private**, centang "Add a README file".
2. Buka github.com/settings/personal-access-tokens > Generate new token (Fine-grained).
   - Repository access: Only select repositories > pilih `tauladan-data`.
   - Permissions > Repository permissions > **Contents: Read and write**.
   - Expiration: pilih masa berlaku terpanjang yang kamu nyaman, catat tanggalnya.
3. Salin token (muncul sekali saja).

## 3. Hubungkan di setiap perangkat

Buka situsnya > klik tombol **Sinkron** di header > isi `NAMA-AKUN/tauladan-data` dan token > Simpan dan sambungkan.
Pertama kali, data yang sudah ada di perangkat itu digabung ke repo data, lalu semua perangkat ikut sama.

## Catatan

- Jangan taruh token di repo situs atau di tempat publik. Token hanya disimpan di browser tiap perangkat (localStorage).
- Token dibatasi ke satu repo data privat, jadi kalau bocor, risikonya terbatas pada file data itu. Cabut lewat halaman token GitHub kalau perlu.
- Perubahan saat offline masuk antrean dan terkirim otomatis begitu online.
- Dua perangkat edit hal yang sama bersamaan: yang terakhir menang. Cocok untuk 1 orang.
- Tiap perubahan menjadi satu commit di repo data (riwayatnya bisa dilihat di GitHub). Perubahan dikirim berkelompok, tidak per ketukan.
- Kalau token kedaluwarsa, status sinkron menampilkan "token ditolak". Buat token baru dan isi lagi lewat tombol Sinkron.
- Backup tambahan: tombol Export/Import di halaman.
