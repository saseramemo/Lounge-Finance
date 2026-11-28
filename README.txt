LOUNGE FINANCE (PWA)

Isi: index.html, manifest.webmanifest, sw.js, folder icons/

Cara pakai:
1. Upload semua isi zip ke hosting HTTPS (Netlify Drop, Cloudflare Pages,
   GitHub Pages, Vercel, dll). Taruh index.html di root.
2. Buka alamatnya di HP.
   - Android (Chrome): menu titik tiga > Install app / Tambahkan ke layar utama
   - iPhone (Safari): Bagikan > Tambah ke Layar Utama
3. Setelah terbuka sekali, aplikasi bisa dipakai tanpa internet.

Catatan:
- Harus lewat HTTPS (atau localhost). Dibuka langsung dari file tidak akan jalan.
- Data tersimpan di browser perangkat masing-masing. Pindah HP atau alamat:
  Menu > Data & Backup > Unduh Backup JSON, lalu Import di perangkat baru.
- Saat update aplikasi, ubah angka versi di sw.js (lounge-finance-v1 -> v2)
  supaya cache lama diganti.
