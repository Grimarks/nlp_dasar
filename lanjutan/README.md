# Materi Lanjutan

Lanjutan dari materi Modul 1-4 di [folder utama repo ini](../README.md). Kerjain itu dulu kalau belum.

Di materi sebelumnya kalian udah tau **alat-alatnya**: preprocessing, TF-IDF, Naive Bayes, BERT, metrik evaluasi. Tapi semuanya dicoba di data mainan (20 ulasan, 10 ulasan film). Di sini kita pakai alat yang sama di **dataset beneran**, dengan **cara kerja yang dipakai di penelitian**.

Topik 01-05 ngajarin alurnya dari data sampai IndoBERT. Topik 06-08 ngebongkar dasar-dasar machine learning, deep learning, dan transformer, plus **bagian-bagian yang bisa diotak-atik** di tiap jenis model.

Pertanyaan yang mau dijawab di materi ini bukan lagi "gimana cara bikin model sentimen?", tapi:

- Gimana caranya tau data kita ada masalah atau ga?
- Gimana ngebandingin dua model dengan jujur?
- Kalau model salah, salahnya di mana dan kenapa?
- Apakah preprocessing beneran ngebantu, atau cuma kebiasaan?
- Tombol mana di model yang beneran ngaruh, dan mana yang cuma buang waktu?
- Gimana nulis hasilnya biar bisa dipertanggungjawabkan di depan dosen?


## Isi folder

Tiap topik ada dua file: **materi** (dipelajari bareng dulu) dan **latihan** (dikerjain sendiri setelahnya).

| Topik | Materi | Latihan | Waktu |
|---|---|---|---|
| Kenalan sama data | `materi_01_kenalan_sama_data.ipynb` | `latihan_01_kenalan_sama_data.ipynb` | 45 + 45 menit |
| Baseline dan eksperimen | `materi_02_baseline_dan_eksperimen.ipynb` | `latihan_02_baseline_dan_eksperimen.ipynb` | 60 + 60 menit |
| Bedah kesalahan dan ablation | `materi_03_bedah_kesalahan_dan_ablation.ipynb` | `latihan_03_bedah_kesalahan_dan_ablation.ipynb` | 60 + 60 menit |
| LSTM dan GRU | `materi_04_lstm_dan_gru.ipynb` | `latihan_04_lstm_dan_gru.ipynb` | 75 + 45 menit |
| Fine-tune IndoBERT | `materi_05_finetune_indobert.ipynb` | `latihan_05_finetune_indobert.ipynb` | 45 + 60 menit |
| Otak-atik machine learning | `materi_06_otak_atik_machine_learning.ipynb` | `latihan_06_otak_atik_machine_learning.ipynb` | 45 + 45 menit |
| Dasar dan otak-atik deep learning | `materi_07_otak_atik_deep_learning.ipynb` | `latihan_07_otak_atik_deep_learning.ipynb` | 60 + 60 menit |
| Dasar dan otak-atik transformer | `materi_08_otak_atik_transformer.ipynb` | `latihan_08_otak_atik_transformer.ipynb` | 60 + 60 menit |

Bedanya:

- **Materi** ngajarin alat-alatnya satu per satu pakai contoh kecil yang bisa dihitung pakai kepala. Isinya kode, penjelasan kenapa kode itu dibutuhin, dan pertanyaan kecil yang jawabannya langsung ada di bawahnya. Semua sel udah dijalankan, jadi outputnya kelihatan.
- **Latihan** pakai dataset SmSA beneran. Soalnya dikosongin, kunci jawabannya dibagikan nanti sama pengajar.

File lain:

| File | Isi |
|---|---|
| `09_baca_paper_dan_nulis_laporan.md` | Cara baca paper, cara nulis laporan eksperimen, template log. Dibaca sendiri. |
| `proyek_mini/BRIEF.md` | Tugas: ulangi semua langkah pakai dataset pilihan sendiri (boleh dari Kaggle). 1-2 minggu. |
| `data/` | Dataset SmSA (train, valid, test) |

Kerjain **urut**. Tiap topik pakai temuan dari topik sebelumnya.


## Cara pakai

1. Pelajari file **materi** dulu, bareng-bareng atau sendiri. Jalanin tiap sel, baca penjelasannya. Tiap ketemu "Coba jawab dulu", pikir 1 menit sebelum baca jawabannya.
2. Buka file **latihan** dengan nomor yang sama. Jalanin dari atas ke bawah, tiap ketemu **Latihan** coba kerjain sendiri. Boleh buka file materi lagi buat nyontek cara pakai alatnya.
3. Kalau udah mentok 10-15 menit, tanya ke pengajar atau diskusi sama teman. Kunci jawaban dibagikan setelah latihannya dibahas bareng.
4. Jawaban yang berupa tulisan (bukan kode) itu **contoh**, bukan satu-satunya jawaban yang benar. Yang penting alasannya masuk akal dan didukung angka.


## Setup

Pakai environment yang sama dengan Modul 1-4. Library yang dipakai:

```
pandas numpy scikit-learn sastrawi torch transformers
```

Kalau udah bisa jalanin Modul 1-4, harusnya semua udah ada. Topik 05 dan 08 butuh download model `indobenchmark/indobert-base-p1` (sekitar 500 MB) waktu pertama kali jalan, jadi pastiin internetnya lancar, atau download dulu di rumah.

Topik 05 dan 08 paling enak dijalanin di MacBook chip M atau Google Colab (GPU). Di laptop CPU biasa bakal lama banget (latihan 08 bisa berjam-jam), jadi pakai Colab.


## Dataset

**SmSA** (Sentiment Analysis on Indonesian document level), bagian dari benchmark **IndoNLU**.

- Sumber: https://github.com/IndoNLP/indonlu (folder `dataset/smsa_doc-sentiment-prosa`)
- Paper: Wilie dkk. (2020), *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*, AACL-IJCNLP 2020
- Lisensi repo: Apache 2.0. Datanya dari Prosa.ai, dipakai untuk keperluan riset dan belajar.

Kalau nanti dipakai di paper, **wajib sitasi** paper IndoNLU-nya.
