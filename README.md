# Analisis Sentimen Ulasan Jogja Smart Service

Model machine learning yang mendeteksi **keluhan warga** pada ulasan aplikasi Jogja Smart Service (Pemkot Yogyakarta) di Google Play Store, agar pengelola layanan bisa memprioritaskan perbaikan.

## Masalah
Ribuan ulasan sulit dibaca satu per satu. Proyek ini menyaring ulasan negatif secara otomatis dan menemukan masalah yang paling sering dikeluhkan.

## Data
- Sumber: ulasan publik Google Play Store, diambil dengan `google-play-scraper`
- 1.342 ulasan berbahasa Indonesia (bintang, isi, tanggal)
- Label sentimen dari bintang: 1-2 = keluhan, 4-5 = bukan keluhan, bintang 3 dibuang
- Data timpang: ±72% bukan keluhan, ±28% keluhan

## Temuan Utama
1. Sebaran bintang berbentuk "U": 271 ulasan bintang 1 dan 808 ulasan bintang 5.
2. Dari 350 ulasan negatif, kata "daftar" muncul di 68 ulasan (±19%) dan "login" di 40 (±11%). Prioritas perbaikan: **pendaftaran akun dan login**.
3. Kata penanda keluhan teratas: bisa 2.13, malah 1.92, sering 1.88, tidak 1.81, di 1.8, daftar 1.77, mau 1.75, gak 1.71

Kombinasi kata negasi dan kata teknis ini menunjukkan keluhan paling banyak terkait gagal daftar dan login.


## Model dan Hasil
TF-IDF + Logistic Regression (`class_weight="balanced"`).

| Metrik (kelas keluhan) | Nilai |
|---|---|
| Recall | 0,87 |
| Precision | 0,69 |
| F1 | 0,77 |

Recall diprioritaskan karena keluhan warga yang terlewat lebih merugikan daripada salah tandai. Accuracy (0,86) tidak dijadikan patokan: model yang selalu menjawab "bukan keluhan" sudah mendapat 72%.

## Keterbatasan
Model berbasis kata belum memahami konteks kalimat. Kalimat positif yang memuat kata "login" (mis. "gampang login") mendapat peluang keluhan 0,45, jadi model masih bisa ragu karena hanya membaca kata, bukan makna kalimat.

## Struktur Proyek
- `notebooks/01_scrape.ipynb`: mengambil data
- `notebooks/02_eda.ipynb`: eksplorasi dan tema keluhan
- `notebooks/03_model.ipynb`: pelatihan dan evaluasi model

## Tentang Saya
Anindya Athaya Priyanti, mahasiswa Data Science.
[LinkedIn](https://www.linkedin.com/in/anindya-athaya)