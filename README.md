# nlp_dasar

Materi dasar NLP buat persiapan ikut riset NLP. Bahasanya Indonesia, contohnya pakai data bahasa Indonesia.

## Urutan belajar

1. **Modul 1-4 (folder utama).** Kenalan sama alat-alatnya: preprocessing, TF-IDF, klasifikasi, evaluasi. Datanya masih kecil biar gampang diikutin.
2. **[Materi lanjutan](lanjutan/)** (folder `lanjutan/`). Alat yang sama dipakai di dataset beneran (SmSA dari IndoNLU), dengan cara kerja yang dipakai di penelitian: cek data, baseline, error analysis, LSTM, sampai fine-tune IndoBERT.

## Isi folder utama

| Modul | Materi | Latihan |
|---|---|---|
| 1. Preprocessing | `modul1_preprocessing.ipynb` | `latihan_modul1_preprocessing.ipynb` |
| 2. Feature extraction | `modul2_feature_extraction.ipynb` | `latihan_modul2_feature_extraction.ipynb` |
| 3. NLP tasks | `modul3_nlp_tasks.ipynb` | `latihan_modul3_nlp_tasks.ipynb` |
| 4. Evaluasi | `modul4_evaluation.ipynb` | `latihan_modul4_evaluasi.ipynb` |

File lain:

| File | Isi |
|---|---|
| `Modul_Pembelajaran_NLP.md` | Ringkasan teori Modul 1-4 |
| `cheat_sheet_referensi_cepat.ipynb` | Contekan kode yang sering dipakai |
| `kuis_pemahaman_konsep.ipynb` | Kuis konsep |
| `latihan_debug_kode.ipynb` | Latihan nyari dan benerin bug |
| `latihan_gabungan_end_to_end.ipynb` | Latihan gabungan Modul 1-4 |
| `Case_Project_Brief.md` + `starter_template.ipynb` | Case project: analisis ulasan produk |
| `dataset_ulasan_produk.csv` | Dataset case project (20 ulasan) |

## Cara pakai

1. Install library: `pip install -r requirements.txt`
2. Kerjain urut dari Modul 1 sampai 4: baca materinya dulu, terus kerjain latihannya.
3. Setelah itu kerjain kuis, latihan debug, latihan gabungan, terus case project.
4. Lanjut ke folder [`lanjutan/`](lanjutan/), baca README-nya dulu.
