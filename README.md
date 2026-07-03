# Gatra-25---Education
Portal Pembelajaran Matematika 
# Gatra 25 — Education

Website portal pembelajaran matematika, galeri karya Gatra 25, dan asisten AI.
Dibangun murni dengan HTML, CSS, dan JavaScript — tidak perlu instalasi apa pun untuk menjalankannya secara lokal.

## Struktur folder

```
gatra25-education/
├── index.html          → Beranda
├── anggota.html        → Menu Anggota Pembuat
├── matematika.html     → Menu Pembelajaran Matematika (materi + kuis otomatis)
├── gatra25.html         → Menu Gatra 25 (karya siswa, penilaian, dokumentasi)
├── ai.html              → Menu Tanya AI
├── tambahan.html        → Menu Tambahan (pengumuman, FAQ, kontak)
├── css/style.css        → Semua gaya tampilan
├── js/data.js            → SEMUA KONTEN yang bisa diedit (lihat di bawah)
├── js/main.js            → Navigasi bersama
├── js/matematika.js      → Logika filter materi & kuis
├── js/gatra.js           → Logika tab Gatra 25
├── js/ai-chat.js         → Logika chat AI
└── assets/               → Tempat menaruh gambar & berkas (PPT, PDF, dsb.)
```

## Cara mengedit isi website (tanpa coding)

Hampir semua konten (anggota, materi, soal kuis, karya siswa, penilaian, dokumentasi)
ada di satu file: **`js/data.js`**. Buka dengan aplikasi teks apa pun (Notepad, VS Code, dll),
ubah teks di antara tanda kutip `" "`, simpan, lalu refresh browser.

Contoh menambah anggota baru — cari `anggotaData` di `js/data.js` dan tambahkan baris:
```js
{ nama: "Nama Baru", peran: "Peran Baru", inisial: "NB" },
```

Pola yang sama berlaku untuk `materiData`, `quizBank`, `karyaSiswa`, `penilaianKarya`, dan `dokumentasi`.

## Menambahkan berkas unduhan asli (PPT, PDF, LKPD, dsb.)

1. Taruh berkas di folder `assets/docs/`.
2. Di `js/data.js`, tambahkan properti `fileUrl: "assets/docs/nama-berkas.pdf"` pada item terkait di `materiData`.
3. Di `js/matematika.js`, ubah tombol Unduh menjadi tautan langsung ke `m.fileUrl`, contoh:
   ```html
   <a href="${m.fileUrl}" class="btn btn-ghost" download>Unduh</a>
   ```

## Menjalankan secara lokal

Karena browser modern membatasi pemanggilan file lokal langsung, jalankan server sederhana:

```bash
cd gatra25-education
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080` di browser.

## Deploy ke hosting (gratis)

Situs ini statis, jadi bisa langsung dideploy ke:
- **GitHub Pages** — unggah folder ini ke repository GitHub, aktifkan Pages di Settings.
- **Netlify / Vercel** — drag-and-drop folder ini ke dashboard mereka.
- **Hosting sekolah** — unggah semua isi folder via FTP/cPanel ke `public_html`.

Tidak perlu proses build — semua file sudah siap pakai.

## Tentang menu Tanya AI (penting)

Menu ini memanggil **Anthropic API** (Claude) langsung dari browser pengguna, menggunakan
API key yang dimasukkan pengguna sendiri di halaman `ai.html`. Key disimpan di
`localStorage` browser pengguna itu sendiri — tidak dikirim ke server lain milik Anda.

**Ini cocok untuk pemakaian pribadi/kelas kecil**, tapi punya keterbatasan:
- Setiap pengguna harus punya API key Anthropic sendiri (dari console.anthropic.com), yang berbayar sesuai pemakaian.
- Untuk situs publik dengan banyak pengguna, sebaiknya key **tidak** ditaruh di sisi klien.

### Upgrade ke backend proxy (disarankan untuk publik luas)

Agar satu API key bisa dipakai bersama tanpa terekspos ke pengguna, buat backend kecil
(misalnya Cloudflare Worker, Vercel Serverless Function, atau Node/Express) yang:
1. Menerima pertanyaan dari `ai.html`,
2. Meneruskannya ke Anthropic API menggunakan API key yang disimpan aman di server (environment variable),
3. Mengirim balik jawabannya ke browser.

Setelah backend siap, ubah URL fetch di `js/ai-chat.js` dari
`https://api.anthropic.com/v1/messages` menjadi URL backend Anda, dan hapus form API key
di `ai.html` karena tidak diperlukan lagi.

## Kustomisasi tampilan

Semua warna, font, dan jarak diatur lewat CSS variables di bagian atas `css/style.css`
(dalam blok `:root`). Ubah nilai hex warna di sana untuk mengganti identitas visual
seluruh situs sekaligus.
