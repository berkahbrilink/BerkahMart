BERKAH MART v0.7.7
Perbaikan pembatalan transaksi toko:
- Membatalkan transaksi mengembalikan stok untuk tiap item (kecuali stok unlimited).
- Transaksi dihapus dari sales sehingga omzet, jumlah transaksi, metode pembayaran, dan dashboard dihitung ulang dari transaksi yang masih aktif.
- Laba kotor/rekap berbasis transaksi aktif akan ikut terkoreksi jika dihitung dari sales; tidak ada saldo kas independen yang dimanipulasi.
- Pembatalan dicatat di bm_voided_sales agar jejak audit tetap ada dan tidak bisa dibatalkan dua kali.
- Hapus semua riwayat membatalkan transaksi satu per satu, mengembalikan stok seluruh item, dan memperbarui laporan.
- Backup/restore kini menyertakan log pembatalan.
Catatan: pengembalian stok hanya bisa dilakukan untuk produk yang masih ditemukan berdasarkan ID produk dalam data lokal.
