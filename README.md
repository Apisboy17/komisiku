# KomisiKu — LaunchHacks V (11–15 Des 2026)

Web pelacak komisi affiliate TikTok/Shopee. Dibangun 11 Des 2026, hari pertama jendela build LaunchHacks V.

## Masalah
Kreator affiliate (seperti Apis) jualan koko tiap hari tapi tidak tahu sudah dapat komisi berapa,
berapa penjualan lagi sampai target, dan produk mana yang paling menguntungkan.
Target Apis: Rp4.000.000 akhir Desember 2026 untuk bayar utang.

## Solusi
Satu halaman web, bisa dibuka di HP, tanpa login, data tersimpan di HP sendiri (localStorage):
- Tambah produk + komisi per penjualan (sudah dimuat: KATSAE BARRON Rp9.100, BAPIN Qavi Rp12.530)
- Catat penjualan per produk + jumlah, riwayat bisa dihapus satu-satu
- Total komisi, progress bar ke target Rp4.000.000, sisa penjualan yang dibutuhkan
- Semua teks besar, cocok untuk HP

## Cara pakai
Buka `index.html` di browser HP/laptop. Tidak butuh server, tidak butuh internet setelah dibuka.
Untuk demo publik: upload file ini ke repo GitHub dan aktifkan GitHub Pages.

## Yang masih harus dilakukan sebelum submit (deadline 16 Des 2026, 09.00 WIB)
1. Apis review dan ubah sendiri sebagian kode/tampilan (aturan LaunchHacks: AI tidak boleh menulis SEMUA kode)
2. Buat repo GitHub publik `komisiku`, upload `index.html`, aktifkan GitHub Pages, catat link demo
3. Rekam video demo tanpa suara (screen recording, maks ~2 menit): tambah produk → catat penjualan → progress naik
4. Submit di Devpost dengan deskripsi di bawah ini

## Draf deskripsi Devpost (cantumkan pemakaian AI secara terbuka)
> KomisiKu adalah pelacak komisi affiliate untuk kreator TikTok/Shopee. Kreator memasukkan
> produk dan komisinya, mencatat setiap penjualan, dan langsung melihat total komisi serta
> berapa penjualan lagi sampai target tercapai. Dibangun dengan HTML/CSS/JavaScript murni,
> tanpa backend, data tersimpan lokal di perangkat. Dibangun selama LaunchHacks V (11–15 Des 2026).
> Penggunaan AI: kerangka awal kode dibantu AI (Muse), lalu direview, diuji, dan disesuaikan
> sendiri oleh pembuat untuk kebutuhan affiliate koko-nya (produk BARRON & BAPIN, target Rp4 juta).

## Hadiah yang dikejar
- Juara 1 $200 / Juara 2 $150 / Juara 3 $100 / Juara 4 $75 / Juara 5 $50
- Best Solo $50 (Apis daftar solo — bisa ditumpuk dengan podium, maks $250)

## Catatan aturan
- Tanpa demo live, tanpa transkrip sesi (berbeda dengan AgentQuest — di sini tidak disyaratkan)
- Jangan pernah taruh kunci/API secret di repo — proyek ini tidak pakai kunci apa pun
