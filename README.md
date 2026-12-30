# GEM AI HUB V1 — TEST

Website AI multi-model dengan Next.js dan OpenRouter. Versi ini sengaja **tanpa database**.

## Fitur
- AI chat dengan streaming jawaban
- Daftar model V1 yang sudah ditentukan
- Riwayat chat sementara di state browser (hilang saat refresh)
- Halaman Model Library
- Free/Premium demo toggle
- Admin demo untuk mengaktifkan/menonaktifkan model (tidak aman untuk produksi)
- API key hanya dibaca oleh server route

## Menjalankan lokal
1. Install Node.js 20 atau lebih baru.
2. Salin `.env.example` menjadi `.env.local`.
3. Isi `OPENROUTER_API_KEY` dengan API key OpenRouter yang valid.
4. Jalankan:
   ```bash
   npm install
   npm run dev
   ```
5. Buka `http://localhost:3000`.

## Deploy ke Vercel
1. Upload folder project ini ke GitHub atau import repository ke Vercel.
2. Di Vercel → Project → Settings → Environment Variables, tambahkan:
   - Name: `OPENROUTER_API_KEY`
   - Value: API key OpenRouter yang valid
   - Environment: Production (dan Preview jika diperlukan)
3. Redeploy project.

**Jangan** menaruh API key di source code, file frontend, atau GitHub. Key yang pernah dikirim ke chat sebaiknya dirotasi jika asli.

## Catatan penting
- Token contoh yang pernah dikirim tidak dimasukkan ke ZIP. Gunakan Environment Variables.
- Daftar model dan ID dapat berubah atau tidak tersedia di akun/provider tertentu. Jika provider menolak model, pilih model aktif yang tersedia di OpenRouter lalu sesuaikan `MODELS` di `components/GemApp.js` dan `ALLOWED_MODELS` di `app/api/chat/route.js`.
- Paket Premium, Admin Panel, dan model toggle di versi ini hanya simulasi browser. Tidak ada autentikasi, pembayaran, penyimpanan server, atau pengamanan admin. Jangan gunakan sebagai layanan publik berbayar.
- API provider dapat menagih penggunaan sesuai harga dan saldo akun. Mulai dengan limit kecil dan pantau pemakaian.
