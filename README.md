# 🍕 Pizza Sales Performance Analysis (Excel)
## 📊 Business Executive Summary
Proyek ini melakukan analisis mendalam terhadap performa penjualan sebuah jaringan ritel pizza selama satu tahun penuh. Dengan mengolah lebih dari 21.000 transaksi unik, analisis ini memberikan gambaran strategis mengenai efisiensi menu, perilaku belanja pelanggan, dan optimasi operasional untuk meningkatkan profitabilitas perusahaan.
### **Key Metrics (KPIs):**
* **Total Revenue:** $817.860
* **Total Unique Orders:** 21.350
* **Average Order Value (AOV):** $38,31
* **Total Pizzas Sold:** 49.574
---
## 🗂 Dataset
- <a href="https://www.kaggle.com/datasets/nextmillionaire/pizza-sales-dataset"> Dataset</a>
- Sumber: Kaggle (Pizza Sales Dataset)
---
## 🛠 Technical Workflow
### **1. Data Cleaning & Preparation**
* **Standardisasi Regional:** Mengonversi pemisah desimal dari format titik ke koma untuk memastikan fungsi agregasi Excel berjalan akurat pada kolom harga.
* **Data Enrichment:** Mengekstraksi komponen waktu dari `order_date` dan `order_time` untuk membangun dimensi analisis Hari, Bulan, dan Jam.
### **2. Data Modeling**
* **Akurasi Transaksi:** Menggunakan rumus **Count(Unique)** pada kolom pivot table `order_id` untuk mendapatkan angka pesanan unik yang presisi (21.350), menghindari perhitungan ganda pada pesanan multi-item.
* **Slicer:** Memberikan fitur filter interaktif berdasarkan kategori, ukuran, dan waktu.
---
## 💡 Strategic Marketing Insights
### **A. Analisis Performa Produk**
* **Best Sellers:** *The Thai Chicken Pizza* memimpin pendapatan dengan total **$43.434**, menunjukkan preferensi kuat pelanggan pada kategori Chicken.
* **Menu Optimization:** *The Brie Carre Pizza* memiliki performa terendah (**$11.588**). Produk ini memerlukan evaluasi apakah perlu dilakukan promosi agresif atau penyesuaian menu untuk mengurangi biaya inventaris.
### **B. Perilaku Pelanggan & Seasonality**
* **Peak Day:** Hari **Jumat (Friday)** adalah hari dengan pendapatan tertinggi mencapai **$136.074**, menandakan lonjakan permintaan yang signifikan di akhir pekan.
* **Peak Hours:** Pesanan memuncak secara konsisten pada pukul **12:00** dan **18:00**, yang merupakan jendela waktu krusial untuk operasional.
### **C. Peluang Pertumbuhan Pendapatan**
* **AOV Strategy:** Dengan rata-rata belanja (**AOV**) sebesar **$38,31**, terdapat peluang untuk menaikkan nilai transaksi melalui strategi *upselling* ukuran pizza, di mana ukuran **Large (L)** memberikan kontribusi revenue terbesar di hampir semua kategori.
---
## 📊 Dashboard Preview
![Pizza Sales Dashboard](dashboard_excel.png)
---
## 🚀 Marketing Recommendations
1. **Promosi Tertarget:** Meluncurkan kampanye iklan digital pada Kamis malam atau Jumat pagi untuk memaksimalkan lonjakan trafik pesanan di hari Jumat.
2. **Paket Bundling:** Membuat paket "Family Meal" dengan kisaran harga $45 - $50 untuk mendorong kenaikan **Average Order Value (AOV)** melampaui rata-rata saat ini.
3. **Efisiensi Staf:** Mengoptimalkan jumlah staf dapur pada jam makan siang (12:00) dan makan malam (18:00) guna menjaga kualitas layanan dan kecepatan pengiriman pesanan.
4. **Persediaan Bahan Baku:** Pertahankan ketersediaan stok bahan baku utama untuk kategori Classic dan gunakan popularitasnya untuk melakukan **cross-selling** dengan produk di kategori yang kurang diminati seperti *The Brie Carre Pizza*.
