# KOPEBI Jember

Prototipe (MVP demo) toko online Koperasi Pegawai Bank Indonesia Jember untuk anggota (Pegawai BI Organik, Non-Organik, dan PPBI).

> **Demo.** Sebagian harga, QRIS, dan nomor admin WhatsApp masih data contoh. Login tidak diverifikasi dan data hanya tersimpan di browser (localStorage).

## Menjalankan
Buka `index.html` di browser, atau lewat server statis (GitHub Pages). Tidak perlu build.

## Fitur
- Katalog 5 unit usaha: Sembako, Sewa Kendaraan, Paket Wisata, Pengadaan Lainnya (snack box, nasi kotak, prasmanan, dll.), dan TELISA (pulsa & token listrik)
- Login simulasi 3 kategori anggota
- Keranjang, ongkir Jember Kota, pembayaran QRIS / Cash-Transfer / Kredit potong gaji (khusus sembako) / tagihan ke Anggaran Unit Kerja, IPEBI, atau Budaya Kerja (CP) (kredit dan anggaran hanya pegawai aktif)
- **Kuitansi KOPEBI (PDF)** otomatis dibuat setelah pesanan, lengkap dengan nama acara, terbilang, dan rekening
- Riwayat pesanan, struk digital, kirim ke WhatsApp admin

## Belum ada
Verifikasi anggota, backend/database, halaman admin, pembayaran sungguhan, stok, tagihan telepon/listrik/air pascabayar.

## Catatan teknis
PDF dibuat di browser dengan [jsPDF](https://github.com/parallax/jsPDF) (MIT), dilampirkan di `vendor/` agar tidak bergantung CDN.
