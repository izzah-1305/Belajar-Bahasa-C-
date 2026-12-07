# 🚀 C++ dari Nol: Kursus Interaktif untuk Pemula

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Tanpa Instalasi](https://img.shields.io/badge/Tanpa-Instalasi-2457D6)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)
![Pemula Friendly](https://img.shields.io/badge/Ramah-Pemula-orange)

> **Belajar C++ langkah demi langkah, langsung di browser.**
> Satu file HTML, tanpa server, tanpa instalasi, tanpa akun. Buka, belajar, dan progresmu tersimpan otomatis.

**🌐 Coba sekarang:** `https://izzah-1305.github.io/kursus-cpp/` 

---

## 👋 Kenapa proyek ini ada?

Halo! Aku **masih pemula** dan sedang belajar C++ dengan bantuan AI. Cara itu terasa sangat efektif, jadi aku membuat sebuah kursus web supaya pengalaman belajar yang sama bisa dinikmati siapa saja: urutan materi yang rapi, penjelasan yang jelas, latihan yang bertahap, dan jeda istirahat supaya tidak burnout.

Proyek ini **belum sempurna**, dan justru di situlah kamu bisa ikut serta. Kalau kamu menemukan bug, punya ide materi baru, atau sekadar ingin memperbaiki salah ketik, **kamu sangat diterima di sini**. Pemula juga boleh. Aku sendiri pemula. 🙌

---

## ✨ Fitur

| Fitur | Penjelasan |
|---|---|
| 📚 **Kurikulum ala W3Schools** | Urutan topik C++ mengikuti alur W3Schools, dari Pengenalan sampai Switch. |
| 🧠 **Penjelasan yang jelas** | Tiap materi berisi penjelasan bahasa Indonesia sederhana plus contoh kode. |
| 🎯 **Kuis 3 tahap** | Tahap 1 **Mudah** (pilihan ganda), tahap 2 **Sedang** dan tahap 3 **Sulit** berupa soal koding bergaya [TLX](https://tlx.toki.id). |
| 🧩 **Tryout tiap 5 materi** | Soal menulis program utuh dengan pemeriksaan otomatis dan contoh solusi. |
| ☕ **Jeda istirahat** | Selesai tryout, ada timer 5 menit untuk minum dan meregangkan badan. |
| 💾 **Auto-save** | Selesai satu materi, progres langsung tersimpan di browser dan dipulihkan saat kamu kembali. |
| 💬 **Tanya tutor** | Ruang bertanya per materi (lihat catatan di bawah). |
| 🌙 **Mode terang dan gelap** | Mengikuti pengaturan perangkatmu. |

---

## 🗺️ Isi Kurikulum

| # | Materi | # | Materi |
|---|---|---|---|
| 1 | Pengenalan dan memulai | 6 | Input pengguna |
| 2 | Sintaks | 7 | Tipe data |
| 3 | Output | 8 | Operator |
| 4 | Komentar | 9 | If...Else |
| 5 | Variabel | 10 | Switch |
| 🏁 | **Tryout 1** (setelah materi 5) | 🏁 | **Tryout 2** (setelah materi 10) |

Rencana ke depan: loop, array, fungsi, struct, pointer, dan OOP. 👇 *Mau bantu? Lihat bagian kontribusi.*

---

## ▶️ Cara Menjalankan

**Paling mudah (online):** buka link GitHub Pages di atas.

**Offline di komputermu:**

```bash
git clone https://github.com/izzah-130/Belajar_Bahasa_C++.git
cd kursus-cpp
# lalu buka index.html dengan browser (klik dua kali juga bisa)
```

Tidak ada `npm install`, tidak ada build. Hanya satu file: `index.html`.

---

## 🤝 Ingin Berkontribusi? Silakan!

Semua level diterima. Kamu tidak perlu jago. Beberapa ide yang bisa kamu ambil:

- 🐛 **Laporkan bug:** buka tab *Issues*, ceritakan apa yang terjadi dan di perangkat/browser apa.
- ✍️ **Perbaiki typo atau penjelasan** yang kurang jelas.
- 📖 **Tambah materi baru:** loop (`while`, `for`), array, fungsi, dan seterusnya.
- 🧪 **Tambah soal koding** bergaya TLX, dengan soal **orisinal** buatanmu sendiri.
- 🎨 **Percantik tampilan** atau tingkatkan aksesibilitas (keyboard, pembaca layar).
- 🧹 **Rapikan kode:** lihat bagian *Catatan teknis* di bawah.

### Langkah singkat 

1. Klik **Fork** di kanan atas halaman repositori ini.
2. Buat cabang baru: `git checkout -b perbaikan-typo-sintaks`
3. Ubah `index.html`, lalu buka di browser untuk memastikan semuanya jalan.
4. Commit dengan pesan yang jelas: `git commit -m "Perbaiki typo di materi Sintaks"`
5. Push, lalu klik **Compare & pull request** di GitHub.
6. Tulis singkat apa yang kamu ubah. Selesai! 🎉



### 🧱 Cara menambah materi

Semua konten ada di array `C` di dalam `index.html`. Satu materi dibuat dengan `L(...)`:

```js
L('Judul materi',
  `<p>Penjelasan dalam HTML sederhana.</p>`,
  `// kode contoh yang tampil di kotak kode`,
  [`Soal pilihan ganda (tahap 1)`, 'jawaban benar', 'salah 1', 'salah 2', 'salah 3'],
  /* dua entri soal berikutnya: lihat Catatan teknis */
)
```

Soal koding tahap 2 dan 3 ada di objek `P`, dengan kunci berupa nomor urut materi (mulai dari 0):

```js
[judul, deskripsi, format masukan, format keluaran,
 contoh masukan, contoh keluaran,
 [[label pemeriksaan, /regex/], ...], solusi]
```

Pemeriksaan dilakukan dengan **regex** terhadap kode yang ditulis pengguna. Tryout memakai `T(...)` dengan pola yang mirip.

---

## ⚠️ Catatan Jujur dan Batasan

- **Pemeriksaan kode bukan kompiler.** Halaman ini hanya mengecek *struktur* kode (misalnya ada `switch` dan `break`), tidak menjalankannya. Pengguna tetap perlu menguji dengan `g++` di komputernya.
- **Tanya tutor** memakai fitur AI yang hanya tersedia saat halaman dibuka lewat Claude. Di GitHub Pages atau saat offline, fitur ini menampilkan pesan bahwa jawaban otomatis belum tersedia. Menghubungkannya ke layanan AI lain adalah ide kontribusi yang bagus.
- **Progres tersimpan di browser** (`localStorage`), bukan di server. Progres tidak ikut pindah antar perangkat dan hilang jika data browser dihapus.

### 🧰 Catatan teknis (kontribusi pertama yang pas!)

Setiap `L(...)` masih menyimpan tiga entri soal. Hanya entri **pertama** yang dipakai sebagai pilihan ganda. Entri ke-2 dan ke-3 adalah sisa dari versi lama dan kini hanya berfungsi sebagai penanda jumlah tahap, karena soalnya sudah digantikan soal koding di `P`. Membersihkannya (tanpa merusak tampilan kuis) adalah tugas yang bagus untuk pemula. 🧹

---

## 🙏 Kredit dan Disclaimer

- Urutan topik mengacu pada [W3Schools C++ Tutorial](https://www.w3schools.com/cpp/). Seluruh teks dan soal di sini ditulis sendiri.
- Gaya soal koding terinspirasi dari [TLX](https://tlx.toki.id) milik TOKI (Tim Olimpiade Komputer Indonesia). Semua soal di sini **orisinal**.
- Proyek ini **tidak berafiliasi** dengan W3Schools maupun TOKI.
- Dibuat dengan bantuan AI oleh seorang pemula yang sedang belajar. ❤️

## 📄 Lisensi

[MIT](LICENSE): bebas dipakai, dipelajari, dan dikembangkan.

---

<p align="center">Kalau proyek ini membantu, kasih ⭐ ya, itu sangat berarti buat pemula sepertiku!</p>
