# FrequencyResponse – Sinyal & Telekomunikasi V3

Website analisis respons frekuensi rangkaian elektronika. Implementasi dalam satu file HTML yang berisi CSS dan JavaScript. Menu: Overview, Data Management, Numerical Computation, Visualization, Evaluation, Engineering Interpretation, Report.

## File
- `index.html`: seluruh tampilan dan logika website, tempatkan di akar (root) repository.
- `README.md`: petunjuk penggunaan dan deployment ini.

## Deploy ke Vercel melalui GitHub (BUKAN GitHub Pages)
1. Masuk ke https://github.com/new dan buat repository **Public**, misalnya `frequencyresponse-sintel`.
2. Ekstrak ZIP ini. Di repository GitHub pilih **Add file > Upload files**, unggah `index.html` dan `README.md` (bukan ZIP). Klik **Commit changes**. Pastikan `index.html` berada langsung di root repository.
3. Masuk ke https://vercel.com/new, pilih **Add New > Project** / **Import Git Repository**, hubungkan akun GitHub bila diminta, dan pilih repo `frequencyresponse-sintel`.
4. Konfigurasi projek Vercel:
   - Framework Preset: **Other** (website HTML statis)
   - Root Directory: **./**
   - Build Command: kosong / tidak perlu
   - Output Directory: kosong / default (jangan arahkan ke `dist`)
5. Klik **Deploy**.
6. Setelah status Ready, buka domain **Production** dari **Settings > Domains** dan uji dari browser Incognito atau HP tanpa login.
7. Jika muncul **You Need Access**, lihat **Settings > Deployment Protection** atau **Security > Deployment Protection**. Pastikan domain produksi tidak terlindungi. Gunakan domain production utama, bukan URL preview/temporary yang panjang. Vercel Authentication harus mengizinkan domain produksi publik (misal Standard Protection) atau dinonaktifkan sesuai kebutuhan.

## Pembaruan otomatis
Edit atau unggah ulang `index.html` ke repository pada branch production (`main`). Vercel akan melakukan deployment ulang setelah commit.

## Penggunaan
- Buka `index.html` langsung untuk menjalankan secara lokal, atau akses domain Vercel sesudah deploy.
- Contoh dataset bawaan berupa simulasi/teori, bukan pengukuran nyata.
- Impor hasil percobaan di menu Data Management.
- Fitur tertentu seperti ekspor Excel/PDF langsung memerlukan koneksi ke library online; CSV dan print-to-PDF merupakan alternatif.

## Privasi data
Website ini bersifat statis. Hosting di Vercel tidak otomatis menambahkan database atau menyimpan data semua pengguna ke server. Gunakan fitur ekspor/simpan project untuk menyimpan hasil pada perangkat.
