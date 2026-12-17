# BeautyShop

A back office for the shop, laid out like Olsera with a dropdown menu on the left, in Veluna pink with a light/dark mode button.

**Open it:** https://nichol1121.github.io/katalog-produk/

## Menu

- **Dasbor**: today's sales, transactions and gross profit, the last 7 days, recent transactions, products to restock
- **Produk & Inventori**
  - Produk: catalog with SKU, barcode, stock, harga modal and harga jual; import from Excel/CSV, export to CSV
  - Inventori: Stok Masuk (updates stock and the average cost price), Stok Keluar, Stok Opname, Pergerakan Stok
- **Marketing**
  - CRM: top spenders, active customers, customers who haven't come back in 60+ days, customer groups, a Chat WA button
  - Voucher & Diskon: percent or fixed-amount vouchers with a minimum spend, maximum discount and dates; pick them in Kasir
- **Pelanggan & Supplier**: contact lists
- **Transaksi & Pembayaran**
  - Kasir: sell at the counter; barcode scanner works in the search box; vouchers and discounts; Tunai, QRIS, Transfer or Debit/Kredit; receipt; stock goes down automatically
  - Penjualan: all sales; cancelling one puts its stock back
  - Pembelian: purchase orders to suppliers; "Terima barang" adds the stock and records a Stok Masuk; mark them paid
  - Pemasukan & Pengeluaran: rent, salaries, electricity and other money in or out
- **Laporan**: Penjualan (revenue, best sellers, payment methods), Laba Rugi (profit and loss), Stok

## Where the data is saved

On github.io, everything is saved only in the browser you use it in (localStorage). Another computer, phone or browser starts empty, and clearing the browser's data deletes it. Use **Ekspor CSV** for backups.
