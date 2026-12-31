# Prediksi Waktu Pengiriman Makanan

Final project Grup 5, Digica Academy Bootcamp Data Science (Desember 2026).

Proyek ini memprediksi lama pengiriman makanan dalam menit (`Time_taken(min)`) dari kondisi lalu lintas, cuaca, jarak, dan kurir. Tujuannya mengganti perkiraan waktu yang pukul rata dengan perkiraan per pesanan.

**Tim:** Ready Rama Rudhyatmojo, Fikri Setiawan ([@setiawanf](https://github.com/setiawanf)), Dave Elyada Gerika ([@Dave-El](https://github.com/Dave-El)), Dirga Hanung Bramantya, Dewi Praptiwi

## Hasil

Model diuji pada 13.678 pesanan (30% data) yang tidak dipakai saat pelatihan.

| Model | MAE (menit) | Meleset maksimal 10 menit |
|---|---|---|
| Tebakan rata-rata | 7,56 | 68,4% |
| Linear Regression / Ridge | 5,12 | 88,3% |
| Decision Tree (tuned) | 3,94 | 94,9% |
| **Random Forest (tuned)** | **3,85** | **95,7%** |

Random Forest paling akurat, dengan RMSE 4,93 menit dan R² 0,72.

Di slide, tebakan rata-rata dibulatkan menjadi 26 menit, jadi angkanya sedikit berbeda (MAE 7,53 dan 72,3%).

![Perbandingan model](images/perbandingan-model.png)

## Temuan utama

- 29,8% pesanan butuh lebih dari 30 menit.
- Saat macet total, 50,6% pesanan lewat 30 menit. Saat jalan lancar hanya 8,7%.
- Di hari biasa, kurir dengan 2–3 pesanan tambahan rata-rata 15,7 menit lebih lama.
- Hari festival rata-rata 19,6 menit lebih lama.

![Durasi menurut lalu lintas](images/lalu-lintas.png)

![Faktor yang paling berpengaruh](images/faktor-penentu.png)

## Isi repository

| File | Isi |
|---|---|
| [`food_delivery_time_prediction.ipynb`](food_delivery_time_prediction.ipynb) | Pembersihan data, EDA, uji statistik, modeling, evaluasi, dan simulasi dampak bisnis |
| [`presentasi-grup-5.pdf`](presentasi-grup-5.pdf) | Slide presentasi, termasuk perbandingan model dan usulan bisnis |

## Cara menjalankan

1. Siapkan dataset (45.593 baris, 20 kolom) di folder yang sama dengan notebook, dengan nama `food-delivery-dataset - food-delivery-dataset.csv`. Dataset tidak disertakan di repository ini.
2. Pasang library: `pip install -r requirements.txt`
3. Buka notebook dan jalankan semua sel dari atas. Tuning Random Forest butuh beberapa menit.

## Keterbatasan

- Data hanya mencakup 44 hari dan belum memuat lama restoran memasak.
- Pesanan yang sangat cepat (di bawah 15 menit) atau sangat lama (di atas 45 menit) masih kurang tepat ditebak.
- Angka rupiah di slide adalah simulasi dengan asumsi, misalnya nilai pesanan Rp50.000, dan belum termasuk biaya sistem.
