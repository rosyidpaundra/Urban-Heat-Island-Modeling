# 🏙️ Urban Heat Island Modeling: Spatial LST Regression via Landsat-8 and Random Forest Regressor

Ekosistem skrip **Google Earth Engine (GEE)** tingkat lanjut untuk memodelkan dan memprediksi spasial *Land Surface Temperature* (LST) sebagai indikator fenomena *Urban Heat Island* (UHI). Proyek ini mengintegrasikan data reflektansi optik satelit **Landsat-8 C02 T1_L2** dengan data emisi cahaya malam hari dari **NOAA/VIIRS**, kemudian melatih algoritma **Random Forest (RF) Machine Learning Mode Regresi** untuk menghasilkan estimasi suhu permukaan dengan resolusi spasial tinggi (30 meter).

---


## 📌 1. Alur Arsitektur Sistem

Pipeline ini mengekstrak nilai parameter biofisik (NDVI, Emisivitas Permukaan) dan aktivitas antropogenik (VIIRS) sebagai variabel prediktor independen untuk memprediksi data target berupa nilai LST absolut berstatus *ground truth* ekstraksi band termal Landsat 8 (Band 10).

```metasql
🧭 PIPELINE REGRESI SPASIAL LST (UHI INTERPRETATION)
├── 🛰️ Data Acquisition & Processing
│   ├── Landsat-8 SR: Masking Awan (`QA_PIXEL`), Komposit Median, Kalkulasi NDVI & Emisivitas
│   └── NOAA/VIIRS Nighttime Lights: Interpolasi Spasial Bilinear & Reproyeksi Skala 30m
├── 📊 Feature Stacking & Sampling
│   ├── Penggabungan Fitur: ['SR_B2', 'SR_B3', 'SR_B4', 'SR_B5', 'SR_B6', 'SR_B7', 'NDVI', 'Emissivity', 'VIIRS']
│   └── Sampling Acak: Generator 3000 Titik Sampel Piksel Bebas Null di Area Studi
├── 🤖 Machine Learning Model Training
│   ├── Data Splitting: Pembagian Proporsi 80% (Data Training) vs 20% (Data Validasi/Testing)
│   └── Konfigurasi Smile Random Forest: 150 Trees, Min Leaf Population 2, Mode REGRESI
└── 📉 Accuracy Validation & Cloud Export
    ├── Metrik Evaluasi: Ekstraksi Otomatis Nilai MAE, RMSE, dan Koefisien Determinasi ($R^2$)
    └── Export Task Manager: Distribusi Otomatis File CSV (Prediksi Uji) & GeoTIFF (Peta LST) ke Drive
```

---

## 🛠️ 2. Tautan Akses Skrip GEE

Seluruh pipeline pemrosesan, pelatihan regresi, hingga pembuatan grafik validasi interaktif dikemas dalam skrip tunggal yang siap dijalankan melalui tautan berikut:

* 🔗 **Akses GEE Code Editor:** [Buka Skrip Regresi LST Random Forest](https://code.earthengine.google.com/fed9b939efb93efe55b1108996c92da2)

---

## 📐 3. Konstruksi Fitur & Formulasi Matematis

Akurasi estimasi suhu pada area urban diperkuat dengan menyuntikkan indeks spektral dan data pancaran antropogenik terestrial ke dalam susunan (*stack*) prediktor:

### A. Normalized Difference Vegetation Index (NDVI)
Digunakan sebagai proksi kerapatan vegetasi penurun suhu permukaan (*cooling effect*):
$$NDVI = \frac{\text{SR\_B5} - \text{SR\_B4}}{\text{SR\_B5} + \text{SR\_B4}}$$

### B. Land Surface Emissivity (LSE)
Nilai emisivitas permukaan bumi dihitung secara matematis menggunakan pendekatan nilai NDVI terisolasi:
$$\text{Emissivity} = 0.97 + 0.0033 \times NDVI$$

### C. Land Surface Temperature (LST °C)
Data target aktual diperoleh dengan mengonversi nilai kecerahan Band Termal 10 dari skala Digital Number (DN) ke Kelvin, lalu dikonversi menjadi Celsius (°C):
$$\text{LST}_{\text{Kelvin}} = (\text{ST\_B10} \times 0.00341802) + 149.0$$
$$\text{LST (°C)} = \text{LST}_{\text{Kelvin}} - 273.15$$

---

## 📊 4. Indikator Evaluasi Validasi Model Regresi

Berbeda dengan sistem klasifikasi diskrit, performa model regresi kontinu ini diuji menggunakan 3 (tiga) metrik statistik utama berdasarkan hasil selisih antara nilai prediksi ($p$) dan nilai aktual ground-truth ($a$):

* **Mean Absolute Error (MAE):** Mengukur rata-rata kesalahan absolut dari hasil prediksi model:
$$\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} |a_i - p_i|$$

* **Root Mean Squared Error (RMSE):** Mengukur magnitudo kesalahan rata-rata kuadrat kuantitatif yang sensitif terhadap deviasi ekstrem:
$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (a_i - p_i)^2}$$

* **Coefficient of Determination ($R^2$ Score):** Mengukur seberapa baik variasi nilai target aktual dapat dijelaskan oleh variabel prediktor independen dalam model:
$$R^2 = 1 - \frac{\text{SS}_{\text{res}}}{\text{SS}_{\text{tot}}}$$

---

## 🚀 5. Panduan Operasional Run Skrip

1. **Definisikan Area Geometri:** Sebelum mengklik tombol jalankan, gambar sebuah poligon area studi Anda menggunakan *Drawing Tools* di panel peta GEE dan pastikan nama variabelnya diubah menjadi `geometry`.
2. **Eksekusi:** Klik tombol **Run** pada panel atas GEE Code Editor.
3. **Analisis Output:**
   * Pantau panel **Console** di sebelah kanan untuk melihat hasil ukuran data split, serta nilai akurasi numerik (MAE, RMSE, $R^2$).
   * Tinjau grafik **Scatterplot Interaktif** (Actual vs Predicted LST) yang otomatis muncul di bawah hasil cetak teks untuk melihat keandalan garis tren regresi model.
4. **Ekspor Data:** Buka tab **Tasks** di panel kanan atas, lalu klik tombol **Run** pada antrean tugas untuk mengunduh tabel prediksi (`.csv`) serta berkas spasial raster LST hasil prediksi (`.tif`) langsung ke Google Drive Anda untuk keperluan analisis lanjutan di QGIS/ArcGIS.

---

## 👥 6. Kolaborasi & Sitasi Peneliti

Hasil keluaran model spasial ini sangat berguna sebagai data pendukung dalam riset perencanaan kota hijau (*green urban planning*), mitigasi perubahan iklim lokal mikro, serta analisis kenyamanan termal wilayah urban.
Berteman di Linkedin https://www.linkedin.com/in/rosyid-paundra/
