# ARABIA WORLD

Website pembelajaran bahasa Arab dasar dengan konsep adventure + mini games. Dibangun menggunakan React dan Vite, sehingga mudah diunggah ke GitHub dan dideploy ke Vercel.

## Fitur demo
- Dashboard dan progres belajar (disimpan di browser melalui localStorage)
- Peta lima area petualangan
- Empat keterampilan: Istima', Kalam, Qira'ah, Kitabah
- Mini game kuis pilihan ganda dengan skor dan XP
- Kamus mini Arab–Indonesia dengan tombol audio pelafalan
- 12 tema materi Bahasa Arab MI kelas 1–6 dengan ungkapan, kosakata, dan latihan
- Audio pelafalan menggunakan fitur Text-to-Speech bawaan browser (Web Speech API)
- Misi harian, achievement, dan leaderboard demo
- Desain responsif untuk desktop dan ponsel

## Jalankan di komputer
Pastikan Node.js 18+ sudah terpasang.

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite (biasanya http://localhost:5173).

## Build untuk produksi
```bash
npm run build
npm run preview
```

## Upload ke GitHub
1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub.
3. Upload seluruh isi folder (bukan folder ZIP-nya), atau jalankan:

```bash
git init
git add .
git commit -m "Initial ARABIA WORLD app"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

## Deploy ke Vercel
1. Login ke Vercel dan pilih **Add New → Project**.
2. Import repository GitHub yang baru dibuat.
3. Framework akan terdeteksi sebagai **Vite**.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Klik **Deploy**.

File `vercel.json` sudah disertakan untuk menangani route fallback.

## Audio bahasa Arab
Tombol **Dengarkan** menggunakan Text-to-Speech bawaan browser/perangkat melalui Web Speech API. Tidak memerlukan file MP3 atau API key. Hasil suara bergantung pada ketersediaan voice Bahasa Arab di perangkat dan browser. Jika tombol tidak mengeluarkan suara, gunakan Chrome/Edge terbaru, periksa volume perangkat, lalu pasang/aktifkan paket suara Bahasa Arab pada pengaturan Text-to-Speech sistem operasi. Pada sebagian perangkat, browser mungkin hanya menyediakan suara default sehingga pelafalan bisa berbeda.

## Catatan pengembangan
Versi ini merupakan prototype frontend. Data progres tersimpan di perangkat/browser yang digunakan. Belum ada akun pengguna, sinkronisasi cloud, dashboard guru, database, ataupun AI percakapan. Untuk penggunaan kelas sungguhan, tahap berikutnya adalah menambahkan Supabase/Firebase, autentikasi, bank soal, dan audio penutur asli. Fitur mikrofon di browser juga perlu diuji pada HTTPS dan perangkat target.
