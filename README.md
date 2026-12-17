# BeautyShop

A back office for the shop, laid out like Olsera with a dropdown menu on the left.

**Open it:** https://nichol1121.github.io/katalog-produk/

## What works

- **Dasbor**: today's sales, transactions and gross profit, the last 7 days, recent transactions, products to restock
- **Produk**: catalog with SKU, barcode, stock, harga modal and harga jual; search, filters, import from Excel/CSV, export to CSV
- **Inventori**: Stok Masuk (updates stock and the average cost price), Stok Keluar, Stok Opname, and Pergerakan Stok (every stock change)
- **Kasir**: sell at the counter; barcode scanner works in the search box; discount; Tunai, QRIS, Transfer or Debit/Kredit; change; receipt; stock goes down automatically
- **Daftar Transaksi**: all sales; cancelling one puts its stock back
- **Pelanggan & Supplier**: contact lists, with how much each customer spent and each supplier delivered
- **Laporan**: sales (revenue, gross profit, best sellers, payment methods) and stock (value per category, items to restock)

Marketing and Penjualan Online are in the menu but not built yet.

## Where the data is saved

On github.io, everything is saved only in the browser you use it in (localStorage). Another computer, phone or browser starts empty, and clearing the browser's data deletes it. Use **Ekspor CSV** for backups.
