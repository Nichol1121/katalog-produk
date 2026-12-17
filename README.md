# BeautyShop

A back office for the shop, laid out like Olsera with a dropdown menu on the left, in Veluna pink with a light/dark mode button.

**Open it:** https://nichol1121.github.io/katalog-produk/

## Install on iPhone or iPad

1. Open the link above in **Safari**.
2. Tap the **Share** button (the square with an arrow pointing up).
3. Tap **Add to Home Screen**, then **Add**.

BeautyShop then opens full screen from its own pink icon, and works without internet once it has been opened online. On iPhone it has a bottom tab bar (Dasbor, Produk, Kasir, Penjualan, Lainnya). On iPad the cashier screen shows the cart next to the products.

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
- **Laporan**: Penjualan (revenue, best sellers, payment methods), Laporan Produk, Laba Rugi (profit and loss), Stok.
  - Laporan Produk has 13 reports, picked from a list like Olsera's: sales by SKU, category, brand and collection (Koleksi), quantity sold, stock on a chosen date, unsold products, remaining stock, stock in, stock out, quantity out, stock movement (start, in, sold, out, adjustments, end) and deleted products (with a Restore button). Columns can be sorted, and every report exports to CSV. Each has a **Buat grafik** button that draws a bar or line chart and saves it as a picture

## Where the data is saved

On github.io, everything is saved only on the device and browser you use it in (localStorage). Another computer, phone or browser starts empty. On iPhone and iPad, the Home Screen app keeps its own data, separate from Safari. Clearing the browser's data deletes it. Use **Ekspor CSV** for backups.
