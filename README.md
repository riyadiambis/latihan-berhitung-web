# Latihan Berhitung

Aplikasi web latihan berhitung untuk anak SD dan TK. Dibuat untuk dipakai langsung saat mengajar les privat, dijalankan dari HP siswa tanpa perlu instalasi.

**Demo:** [riyadiambis.github.io/latihan-berhitung-web](https://riyadiambis.github.io/latihan-berhitung-web/)

---

## Latar Belakang

Selain mengajar SMA dan SMP saya juga mengajar les untuk TK dan SD, yang mana dalam materi saya suka mengajarkan metode jarimatika. Masalah yang saya temui adalah siswa perlu latihan berulang, tetapi menyusun soal manual setiap pertemuan memakan waktu, dan saya tidak punya catatan terstruktur tentang bagian mana yang masih lemah pada tiap anak.

Aplikasi ini menjawab keduanya. Soal dibuat otomatis dan acak, lalu setiap sesi menghasilkan rekap yang menunjukkan angka atau operasi mana yang perlu diulang di pertemuan berikutnya.

---

## Tangkapan Layar

| Halaman Pengaturan | Soal Perkalian | Rekap Hasil |
|---|---|---|
| ![Pengaturan](screenshots/pengaturan.png) | ![Soal](screenshots/soal.png) | ![Rekap](screenshots/rekap.png) |

---

## Fitur

### Mode Perkalian
Soal disusun berdasarkan pengelompokan jarimatika, sehingga sesuai dengan urutan materi yang diajarkan:

| Kelompok | Angka | Keterangan |
|---|---|---|
| Kelompok 1 | 1, 10 | Perkalian dasar |
| Kelompok 2 | 2, 3, 4 | Kelipatan kecil |
| Kelompok 3 | 5, 9 | Pola khusus jarimatika |
| Kelompok 4 | 6, 7, 8 | Tingkat lanjut |

Kelompok dapat dipilih satu atau digabungkan sekaligus.

### Mode Tambah dan Kurang
Ditujukan untuk siswa TK sampai kelas 1 yang masih memerlukan bantuan visual. Soal ditampilkan dalam bentuk kumpulan benda (emoji) yang diacak setiap soal.

- **Pertambahan:** dua kelompok benda dipisahkan tanda tambah
- **Pengurangan:** satu kelompok benda, bagian yang dikurangi ditampilkan pudar dan dicoret
- **Campuran:** kedua operasi muncul bergantian secara acak
- Batas angka dapat diatur sampai 5, 10, atau 20
- Hasil pengurangan dijamin tidak pernah negatif

### Pilihan Jawaban yang Dirancang
Jawaban salah tidak diambil secara acak, melainkan diturunkan dari kesalahan yang umum dilakukan anak. Untuk soal `a x b` dengan hasil `h`, kandidat pengecoh berasal dari:

```
a*(b+1), a*(b-1), (a+1)*b, (a-1)*b,
h+a, h-a, h+b, h-b, h+1, h-1, a+b
```

Pendekatan ini membuat siswa benar-benar menghitung, bukan menebak berdasarkan selisih angka yang mencolok.

### Rekap untuk Pengajar
Di akhir setiap sesi ditampilkan persentase keberhasilan per angka (mode perkalian) atau per operasi (mode tambah dan kurang). Bagian dengan persentase di bawah 70 persen ditandai sebagai perlu diulang.

---

## Teknologi

- HTML, CSS, dan JavaScript murni tanpa framework
- Satu berkas `index.html`, tanpa proses build
- Web Audio API untuk umpan balik suara, tanpa berkas audio eksternal
- Font Baloo 2 dan Nunito dari Google Fonts
- Dihosting di GitHub Pages

Aplikasi berjalan sepenuhnya di sisi klien, sehingga tidak memerlukan server maupun basis data.

---

## Menjalankan Secara Lokal

```bash
git clone https://github.com/riyadiambis/latihan-berhitung-web.git
cd latihan-berhitung-web
```

Buka `index.html` langsung di peramban, atau jalankan server statis sederhana:

```bash
python -m http.server 8000
```

Lalu akses `http://localhost:8000`.

---

## Rencana Pengembangan

- [ ] Menyimpan nama siswa dan riwayat sesi di perangkat
- [ ] Grafik perkembangan per siswa antar pertemuan
- [ ] Ekspor rekap untuk laporan bulanan kepada orang tua
- [ ] Mode pembagian

---

## Penulis

**Rahmat Riyadi**
Mahasiswa Informatika, Universitas Mulawarman

[GitHub](https://github.com/riyadiambis) · [LinkedIn](https://linkedin.com/in/rahmatriyadi212)
