# Tugas: Refactor proyek SvelteKit agar mudah dibaca (ala Laravel)

Saat ini logika menyatu di `+page.server.ts` / `+server.ts`. Rapikan TANPA mengubah
perilaku aplikasi, tampilan, URL, maupun skema database.

## Struktur target
src/lib/server/
  db/
  shared/          (errors.ts, authorize.ts)
  modules/<fitur>/
    <fitur>.schema.ts    (validasi)
    <fitur>.service.ts   (logika bisnis dan query)
    <fitur>.policy.ts    (hak akses)
    <fitur>.resource.ts  (penyaringan data keluar)

## Aturan
- Route hanya mengurus request, validasi, memanggil service, dan response.
- Service tidak memakai `fail`, `redirect`, `error`, atau `cookies`.
- Pemeriksaan hak akses dilakukan di service melalui policy.
- Buat policy/resource hanya jika memang dibutuhkan.
- Tanpa repository, class, atau dependency injection jika tidak diperlukan.
- Pakai ORM dan library yang sudah ada. Tanyakan sebelum menambah dependency.
- Gunakan transaction jika satu proses menulis ke beberapa tabel.
- Tulis TypeScript dengan tipe jelas, hindari `any`, gunakan nama yang deskriptif.

## Cara kerja
1. Pelajari proyek, lalu laporkan struktur saat ini, daftar fitur, dan rencana
   refactor. JANGAN ubah kode sebelum saya setuju.
2. Kerjakan satu fitur per tahap, dimulai dari yang paling sederhana.
3. Setelah tiap tahap, jalankan `check`, `build`, dan test yang tersedia.
4. Laporkan file yang berubah dan cara mengujinya manual, lalu tunggu persetujuan saya.
5. Jika menemukan bug atau celah keamanan, laporkan terpisah. Jangan diperbaiki diam-diam.
