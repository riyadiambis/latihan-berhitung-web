# Perencanaan Aplikasi Latihan Berhitung untuk Anak SD

## Ringkasan Proyek

Aplikasi web **satu file HTML statis** (HTML + CSS + JavaScript dalam satu file) untuk latihan berhitung anak SD. Tanpa framework, tanpa build step, bisa langsung di-host di GitHub Pages.

**File output:** `index.html` (satu-satunya file yang perlu dibuat)

---

## Arsitektur Aplikasi

Aplikasi terdiri dari **4 layar (screen)** yang ditampilkan bergantian menggunakan manipulasi CSS `display`:

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│  Layar 1    │───▶│  Layar 2     │───▶│  Layar 3    │───▶│  Layar 4     │
│  Pilih Mode │    │  Pengaturan  │    │  Soal       │    │  Rekap Akhir │
└─────────────┘    └──────────────┘    └─────────────┘    └──────────────┘
                                            ▲    │
                                            └────┘
                                        (soal berikutnya)
```

Setiap layar adalah satu `<div>` dengan class unik. Hanya satu yang `display: block` pada satu waktu, sisanya `display: none`.

---

## Tahap 1 — Struktur HTML

Buat kerangka HTML lengkap di dalam satu file `index.html`. Semua CSS ditulis di dalam tag `<style>`, semua JavaScript di dalam tag `<script>`.

### 1.1 Head

- `<meta charset="UTF-8">`
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` (wajib untuk tampilan HP)
- `<title>Latihan Berhitung</title>`
- Tag `<style>` berisi seluruh CSS

### 1.2 Body — Empat Div Layar

Buat empat `<div>` utama:

#### Layar 1: `<div id="screen-menu">`
- Judul aplikasi: "Latihan Berhitung"
- Dua tombol besar:
  - "Perkalian (Jarimatika)" → pindah ke Layar 2 mode perkalian
  - "Tambah & Kurang" → pindah ke Layar 2 mode tambah-kurang

#### Layar 2: `<div id="screen-settings">` (awalnya `display: none`)
- **Jika mode Perkalian**, tampilkan:
  - Judul: "Pilih Kelompok Jarimatika"
  - 4 tombol toggle (checkbox visual) untuk kelompok:
    - Kelompok 1: angka 1 dan 10
    - Kelompok 2: angka 2, 3, 4
    - Kelompok 3: angka 5 dan 9
    - Kelompok 4: angka 6, 7, 8
  - Minimal 1 kelompok harus dipilih, validasi sebelum lanjut
- **Jika mode Tambah/Kurang**, tampilkan:
  - Judul: "Pilih Operasi"
  - 3 tombol radio visual: Pertambahan / Pengurangan / Campuran
  - Pilih batas angka: 5, 10, atau 20 (tombol radio visual)
- **Pengaturan umum** (tampil di kedua mode):
  - Jumlah opsi jawaban: 2 atau 3 (tombol radio visual)
  - Jumlah soal: 10, 20, atau 30 (tombol radio visual)
- Tombol "Mulai" → pindah ke Layar 3

#### Layar 3: `<div id="screen-quiz">` (awalnya `display: none`)
- Progress bar di atas (soal ke-N dari total)
- Area soal:
  - Teks soal (misal "3 × 7 = ?")
  - Area visual emoji (khusus mode tambah/kurang)
- Tombol-tombol jawaban (2 atau 3 tombol besar)
- Feedback singkat setelah menjawab (benar ✓ / salah ✗ + jawaban benar)

#### Layar 4: `<div id="screen-result">` (awalnya `display: none`)
- Judul: "Hasil Latihan"
- Skor total: "Benar: X dari Y (Z%)"
- Tabel rincian (lihat bagian Rekap)
- Tombol "Ulangi" → kembali ke Layar 2 dengan pengaturan sama
- Tombol "Menu Utama" → kembali ke Layar 1

---

## Tahap 2 — CSS (Seluruh Styling)

Semua CSS ditulis di dalam tag `<style>` di `<head>`.

### 2.1 Desain Dasar

- **Font**: gunakan `system-ui, -apple-system, sans-serif` (tidak perlu load font eksternal, agar file mandiri)
- **Warna utama**: palet cerah ramah anak. Sarankan:
  - Background: gradien lembut (`#f0f4ff` ke `#e8f5e9`)
  - Tombol jawaban: warna solid cerah (biru `#4285f4`, hijau `#34a853`, oranye `#fbbc04`)
  - Benar: hijau `#34a853`
  - Salah: merah `#ea4335`
- **Border-radius**: gunakan `12px–16px` pada tombol dan kartu agar terasa lembut

### 2.2 Responsif Mobile-First

- `max-width: 480px` pada container utama, `margin: 0 auto`
- Tombol jawaban: `width: 100%`, `min-height: 56px`, `font-size: 1.4rem`
- Gunakan Flexbox untuk layout vertikal
- Pastikan tidak ada scroll horizontal
- Emoji visual: `font-size: 2rem`, tampilkan dalam grid `display: flex; flex-wrap: wrap; gap: 8px`

### 2.3 Animasi Sederhana

- Transisi pada tombol: `transition: transform 0.1s, background 0.2s`
- Efek tekan: `transform: scale(0.96)` pada `:active`
- Feedback benar/salah: warna background berubah sesaat (0.8 detik) lalu otomatis ke soal berikutnya

### 2.4 Gaya Khusus Emoji Pengurangan

- Emoji yang "diambil" (dicoret): gunakan class CSS khusus:
  ```css
  .emoji-removed {
      opacity: 0.3;
      text-decoration: line-through;
      text-decoration-color: red;
      text-decoration-thickness: 3px;
  }
  ```

### 2.5 Progress Bar

- Bar horizontal di atas layar soal
- Lebar proporsional: `width: (current/total * 100)%`
- Warna: gradien hijau

---

## Tahap 3 — JavaScript (Logika Aplikasi)

Semua JavaScript ditulis di dalam tag `<script>` sebelum `</body>`.

### 3.1 State Aplikasi

Buat satu objek global `state` yang menyimpan:

```
state = {
    mode: 'perkalian' | 'tambah-kurang',
    // Perkalian
    selectedGroups: [],           // array kelompok terpilih, misal [1, 3]
    // Tambah/Kurang
    operation: 'tambah' | 'kurang' | 'campuran',
    numberLimit: 5 | 10 | 20,
    // Umum
    optionCount: 2 | 3,
    totalQuestions: 10 | 20 | 30,
    currentQuestion: 0,
    score: 0,
    questions: [],               // array soal yang di-generate
    answers: [],                 // array jawaban user (untuk rekap)
}
```

### 3.2 Definisi Data Tetap

#### Kelompok Jarimatika
```
GROUPS = {
    1: [1, 10],
    2: [2, 3, 4],
    3: [5, 9],
    4: [6, 7, 8]
}
```

#### Daftar Emoji
```
EMOJI_LIST = [
    { name: 'apel', emoji: '🍎' },
    { name: 'permen', emoji: '🍬' },
    { name: 'bintang', emoji: '⭐' },
    { name: 'ikan', emoji: '🐟' },
    { name: 'bola', emoji: '⚽' },
    { name: 'kue', emoji: '🧁' },
    { name: 'kucing', emoji: '🐱' },
    { name: 'bunga', emoji: '🌸' }
]
```

### 3.3 Fungsi Navigasi Layar

Buat fungsi `showScreen(screenId)` yang:
1. Sembunyikan semua div layar (`display: none`)
2. Tampilkan div dengan id yang diminta (`display: block`)

### 3.4 Fungsi Generate Soal

#### Mode Perkalian: `generateMultiplicationQuestion()`

1. Ambil array angka dari semua kelompok terpilih, gabungkan jadi satu array. Contoh: jika kelompok 1 dan 3 dipilih → `[1, 10, 5, 9]`
2. Pilih `a` acak dari array gabungan
3. Pilih `b` acak dari 1 sampai 10
4. Hitung `h = a * b` (jawaban benar)
5. Generate pengecoh (lihat aturan di bawah)
6. Kembalikan objek soal:
   ```
   {
       type: 'perkalian',
       a: a,
       b: b,
       answer: h,
       text: `${a} × ${b} = ?`,
       options: [array opsi yang sudah diacak posisinya]
   }
   ```

#### Mode Tambah/Kurang: `generateAddSubQuestion()`

1. Tentukan operasi untuk soal ini:
   - Jika `operation === 'campuran'`: acak antara 'tambah' dan 'kurang'
   - Selain itu: gunakan `operation` yang dipilih
2. Generate angka `a` dan `b`:
   - Jika tambah: `a` acak 0 sampai `numberLimit`, `b` acak 0 sampai `numberLimit - a` (agar `a + b ≤ numberLimit`)
   - Jika kurang: `a` acak 0 sampai `numberLimit`, `b` acak 0 sampai `a` (agar `a - b ≥ 0`)
3. Hitung `h` (jawaban benar)
4. Pilih emoji acak dari `EMOJI_LIST` (satu jenis per soal)
5. Generate pengecoh (lihat aturan di bawah)
6. Kembalikan objek soal:
   ```
   {
       type: 'tambah' | 'kurang',
       a: a,
       b: b,
       answer: h,
       emoji: { name, emoji },
       options: [array opsi yang sudah diacak posisinya]
   }
   ```

### 3.5 Fungsi Generate Pengecoh (PENTING — IKUTI DENGAN TELITI)

Ini bagian krusial. Pengecoh **bukan angka acak**, tapi diambil dari kesalahan yang biasa dilakukan anak.

#### `generateDistractors(type, a, b, h, count)`

Parameter:
- `type`: 'perkalian' atau 'tambah' / 'kurang'
- `a`, `b`: operand soal
- `h`: jawaban benar
- `count`: jumlah pengecoh yang dibutuhkan (= `optionCount - 1`)

Langkah:

1. **Buat daftar kandidat pengecoh:**

   **Jika `type === 'perkalian'`:**
   ```
   kandidat = [
       a * (b + 1),
       a * (b - 1),
       (a + 1) * b,
       (a - 1) * b,
       h + a,
       h - a,
       h + b,
       h - b,
       h + 1,
       h - 1,
       a + b
   ]
   ```

   **Jika `type === 'tambah'` atau `type === 'kurang'`:**
   ```
   kandidat = [
       h + 1,
       h - 1,
       h + 2,
       h - 2,
       a,
       b
   ]
   ```

2. **Filter kandidat:**
   - Buang yang nilainya sama dengan `h` (jawaban benar)
   - Buang yang nilainya negatif (< 0)
   - Buang duplikat (gunakan `Set` atau filter manual)

3. **Acak urutan kandidat** (gunakan Fisher-Yates shuffle atau `sort(() => Math.random() - 0.5)`)

4. **Ambil `count` kandidat pertama** sebagai pengecoh

5. **Fallback**: jika kandidat kurang dari `count`, tambahkan angka terdekat yang belum ada (misal `h + 3`, `h - 3`, dst.) sampai cukup. Ini jarang terjadi, tapi harus ditangani agar tidak error.

6. **Gabungkan jawaban benar + pengecoh**, lalu **acak posisinya**. Kembalikan sebagai array `options`.

### 3.6 Fungsi Render Soal

#### `renderQuestion(question)`

1. Update progress bar
2. Tampilkan teks soal
3. **Jika mode tambah/kurang**, render visual emoji:

   **Pertambahan** (`a + b`):
   - Tampilkan `a` emoji normal, lalu tanda `+` (teks), lalu `b` emoji normal
   - Contoh untuk 3 + 2 dengan emoji apel: 🍎🍎🍎 + 🍎🍎

   **Pengurangan** (`a - b`):
   - Tampilkan `a` emoji total
   - `b` emoji terakhir diberi class `emoji-removed` (pudar + dicoret)
   - Contoh untuk 5 - 2 dengan emoji bintang: ⭐⭐⭐ ~~⭐⭐~~ (2 terakhir pudar dicoret)

4. Render tombol jawaban (sesuai jumlah opsi)
5. Pasang event listener pada setiap tombol

### 3.7 Fungsi Cek Jawaban

#### `checkAnswer(selectedAnswer, question)`

1. Simpan jawaban ke `state.answers[]`:
   ```
   { question: question, userAnswer: selectedAnswer, correct: (selectedAnswer === question.answer) }
   ```
2. Jika benar: tambah `state.score`, beri feedback visual hijau ✓
3. Jika salah: beri feedback visual merah ✗, tampilkan jawaban benar
4. **Tunggu 0.8 detik** (gunakan `setTimeout`), lalu:
   - Jika masih ada soal: render soal berikutnya
   - Jika sudah habis: tampilkan Layar 4 (rekap)
5. **Disable semua tombol** selama jeda 0.8 detik agar tidak bisa klik dua kali

### 3.8 Fungsi Mulai Sesi

#### `startSession()`

1. Validasi pengaturan (minimal 1 kelompok terpilih untuk mode perkalian)
2. Reset `state.currentQuestion`, `state.score`, `state.questions`, `state.answers`
3. Generate semua soal sekaligus (loop `totalQuestions` kali, panggil fungsi generate yang sesuai, simpan ke `state.questions[]`)
4. Pindah ke Layar 3
5. Render soal pertama

### 3.9 Fungsi Rekap Akhir Sesi

#### `showResults()`

1. Hitung skor total dan persentase
2. **Mode Perkalian** — rincian per angka:
   - Dari `state.answers[]`, kelompokkan berdasarkan nilai `a` (faktor dari kelompok jarimatika)
   - Untuk setiap angka `a`, hitung: total soal, jumlah benar, persentase
   - Tampilkan dalam tabel:
     ```
     | Angka | Benar | Total | Persen |
     |-------|-------|-------|--------|
     | 3     | 2     | 4     | 50% ⚠ |
     | 5     | 5     | 5     | 100%   |
     ```
   - Baris dengan persentase < 70%: beri warna merah/oranye dan label "⚠ Perlu diulang"

3. **Mode Tambah/Kurang** — rincian per operasi:
   - Kelompokkan berdasarkan tipe operasi (`tambah` / `kurang`)
   - Untuk setiap operasi, hitung: total soal, jumlah benar, persentase
   - Format tabel serupa, tandai yang < 70%

4. Tampilkan tombol "Ulangi" dan "Menu Utama"

---

## Tahap 4 — Event Listeners & Inisialisasi

Di akhir `<script>`, pasang semua event listener:

1. **Tombol menu utama** (Layar 1):
   - Tombol "Perkalian" → set `state.mode = 'perkalian'`, tampilkan pengaturan perkalian, pindah Layar 2
   - Tombol "Tambah & Kurang" → set `state.mode = 'tambah-kurang'`, tampilkan pengaturan tambah/kurang, pindah Layar 2

2. **Tombol pengaturan** (Layar 2):
   - Toggle kelompok jarimatika (bisa pilih lebih dari satu)
   - Radio operasi, batas angka, jumlah opsi, jumlah soal
   - Tombol "Mulai" → panggil `startSession()`

3. **Tombol jawaban** (Layar 3): dipasang secara dinamis di `renderQuestion()`

4. **Tombol rekap** (Layar 4):
   - "Ulangi" → panggil `startSession()` (dengan pengaturan sama)
   - "Menu Utama" → pindah ke Layar 1

5. **Inisialisasi**: panggil `showScreen('screen-menu')` saat halaman load

---

## Tahap 5 — Testing & Polish

### 5.1 Uji Kasus yang Harus Dicek

- [ ] Mode perkalian dengan 1 kelompok terpilih
- [ ] Mode perkalian dengan semua kelompok terpilih
- [ ] Mode tambah dengan batas 5 — pastikan tidak ada soal yang hasilnya > 5
- [ ] Mode kurang — pastikan tidak ada hasil negatif
- [ ] Mode campuran — pastikan ada soal tambah dan kurang
- [ ] Pengecoh tidak ada yang sama dengan jawaban benar
- [ ] Pengecoh tidak ada yang negatif
- [ ] Pengecoh tidak ada duplikat di antara opsi
- [ ] Jumlah opsi sesuai pengaturan (2 atau 3)
- [ ] Rekap: persentase per angka (perkalian) dan per operasi (tambah/kurang) benar
- [ ] Tampilan di layar HP (viewport 375px) tidak overflow horizontal
- [ ] Tombol cukup besar untuk jari anak

### 5.2 Polish

- Pastikan emoji render dengan benar di berbagai browser
- Pastikan tabel rekap tidak terpotong di layar kecil (gunakan `overflow-x: auto` jika perlu)
- Tambahkan `<noscript>` message: "Aplikasi ini membutuhkan JavaScript"

---

## Ringkasan File yang Dibuat

| File         | Isi                                           |
|--------------|-----------------------------------------------|
| `index.html` | Satu file lengkap: HTML + `<style>` + `<script>` |

**Tidak ada file lain yang diperlukan.** Tidak ada dependensi eksternal, tidak ada CDN, tidak ada npm. Cukup satu file `index.html` yang bisa langsung dibuka di browser atau di-deploy ke GitHub Pages.

---

## Catatan untuk AI Implementor

1. **Jangan skip aturan pengecoh.** Ini bagian terpenting dari segi pedagogis. Baca ulang bagian 3.5 sebelum menulis kode.
2. **Mobile-first.** Semua elemen harus nyaman di-tap di layar HP. Tombol minimal tinggi 48px, lebih baik 56px.
3. **Bahasa Indonesia.** Semua teks UI dalam Bahasa Indonesia. Tidak ada teks bahasa Inggris yang terlihat oleh pengguna.
4. **Satu file.** Jangan pecah ke file terpisah. Semua dalam `index.html`.
5. **Tidak ada console.log di produksi.** Hapus semua debug log sebelum finalisasi.
6. **Desain cerah dan ceria** — ini untuk anak SD. Gunakan warna-warna cerah, border radius besar, dan emoji sebagai elemen dekoratif.
