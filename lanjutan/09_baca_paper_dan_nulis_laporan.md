# 06 - Baca Paper dan Nulis Laporan

Di penelitian, ngoding itu cuma setengah kerjaan. Setengahnya lagi: **baca paper orang** biar tau udah sampai mana bidangnya, dan **nulis hasil kalian** biar orang lain bisa percaya dan ngulang eksperimen kalian.

File ini ga ada kodenya. Baca, terus praktikin pakai paper IndoNLU.


## Bagian 1: Cara baca paper tanpa pusing

Jangan baca paper dari awal sampai akhir kayak baca novel. Bacanya bertahap, 3 kali.

**Baca pertama (10 menit): ini paper tentang apa?**

Baca cuma: judul, abstrak, gambar dan tabel, kesimpulan. Lewatin semua yang lain. Setelah ini kalian harus bisa jawab:

- Masalah apa yang mau diselesaiin?
- Datanya apa?
- Hasil utamanya apa? (biasanya ada di tabel paling besar)

Kalau ga relevan sama penelitian kalian, berhenti di sini. Ga apa-apa. Kebanyakan paper memang cuma perlu dibaca sampai tahap ini.

**Baca kedua (30-60 menit): mereka ngapain aja?**

Baca bagian metode dan eksperimen. Fokus ke:

- Dataset: ukurannya berapa, split-nya gimana, sumbernya dari mana
- Baseline: dibandingin sama apa aja
- Metrik: pakai accuracy, macro F1, weighted F1, atau yang lain? (ini sering beda antar paper dan bikin angka ga bisa dibandingin)
- Setting: learning rate, epoch, batch size, berapa kali di-run

Rumus atau penjelasan matematika yang susah boleh dilewatin dulu.

**Baca ketiga (opsional): bisa ga aku ngulang ini?**

Baru dibaca detail kalau kalian mau **replikasi** (ngulang eksperimennya) atau mau bikin metode lanjutan dari paper itu. Di tahap ini cek juga: kodenya dirilis ga? Datanya bisa didownload ga?


## Latihan: baca paper IndoNLU

Paper: Wilie dkk. (2020), *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*. Cari di arXiv atau ACL Anthology.

Isi tabel ini setelah baca pertama dan kedua:

| Pertanyaan | Jawaban |
|---|---|
| Masalah yang mau diselesaiin | |
| Ada berapa task di benchmark ini? | |
| Task SmSA itu task apa, datanya dari mana? | |
| Metrik yang dipakai buat SmSA | |
| Model apa aja yang dibandingin? | |
| F1 tertinggi di SmSA, pakai model apa? | |
| Hal yang kalian ga ngerti (tulis aja, nanti tanya) | |

<details>
<summary>Contoh jawaban (buka setelah ngisi sendiri)</summary>

| Pertanyaan | Jawaban |
|---|---|
| Masalah yang mau diselesaiin | Belum ada benchmark standar buat NLP bahasa Indonesia, jadi hasil penelitian susah dibandingin satu sama lain. Model pretrained bahasa Indonesia yang bagus juga masih sedikit. |
| Ada berapa task di benchmark ini? | 12 task, mulai dari klasifikasi kalimat (sentimen, emosi, dll) sampai sequence labeling (POS tagging, NER, dll). |
| Task SmSA itu task apa, datanya dari mana? | Analisis sentimen level dokumen, 3 kelas (positif, netral, negatif). Datanya dari Prosa.ai, isinya komentar dan ulasan dari berbagai platform online. |
| Metrik yang dipakai buat SmSA | Macro F1 (cek lagi di paper, biasain verifikasi sendiri) |
| Model apa aja yang dibandingin? | Model klasik/scratch dan model pretrained, termasuk mBERT, XLM-R, dan IndoBERT yang mereka latih sendiri dengan data Indo4B |
| F1 tertinggi di SmSA, pakai model apa? | Isi sendiri dari tabel di paper. Jangan percaya angka dari orang lain (termasuk dari file ini). |

</details>


## Bagian 2: Log eksperimen

Mulai sekarang, **tiap kali run eksperimen, catat**. Jangan ngandelin ingatan. Dua minggu lagi kalian pasti lupa skor 0.84 itu pakai setting apa.

Paling gampang pakai spreadsheet (Google Sheets atau Excel) dengan kolom kayak gini:

| tanggal | id | model | data_train | preprocessing | setting | seed | val_macro_f1 | test_macro_f1 | catatan |
|---|---|---|---|---|---|---|---|---|---|
| 2026-10-15 | e01 | majority | 11000 | - | - | - | 0.2456 | - | baseline bawah |
| 2026-10-15 | e02 | TF-IDF + NB | 11000 | - | default | - | 0.6680 | - | neutral hampir ga ketebak |
| 2026-10-15 | e03 | TF-IDF (1,2) + SVM | 11000 | - | min_df=2 | - | 0.8496 | - | terbaik di valid |
| 2026-10-16 | e04 | IndoBERT-base | 3000 | - | lr 2e-5, 2 ep, bs 16 | 42 | 0.9030 | - | ~2 menit di M1 |

Aturannya:

- **Semua dicatat, termasuk yang gagal.** Eksperimen yang hasilnya jelek itu informasi juga ("udah dicoba, ga ngaruh").
- Kolom `test_macro_f1` **kosongin** sampai model final dipilih. Biar ga kegoda ngintip.
- Kolom `catatan` itu yang paling berguna nanti waktu nulis pembahasan.


## Bagian 3: Nulis laporan eksperimen

Format ini dipakai buat proyek mini, dan strukturnya mirip bagian "Metode" dan "Hasil" di paper. Panjangnya 2-4 halaman cukup.

### 1. Pendahuluan (1 paragraf)

Masalahnya apa, kenapa penting, kalian mau ngapain.

### 2. Dataset

- Sumber dan lisensi (link + sitasi kalau ada paper-nya)
- Jumlah data per split, distribusi label per split (tabel)
- Temuan dari pengecekan data: duplikat, overlap antar split, panjang teks, contoh label yang meragukan
- Kalau kalian bikin split sendiri, jelasin caranya (misal stratified, 80/10/10, `random_state=42`)

### 3. Metode

- Preprocessing yang dipakai, dan **alasannya**
- Model yang dibandingin, termasuk baseline
- Setting penting (hyperparameter, jumlah epoch, seed)
- Metrik evaluasi dan **kenapa** pilih metrik itu

### 4. Hasil

Tabel utama, kurang lebih kayak gini:

| Model | Val macro F1 | Test macro F1 |
|---|---|---|
| Majority baseline | 0.246 | 0.196 |
| TF-IDF (1,2) + SVM | 0.850 | 0.769 |
| BiLSTM | 0.860 | 0.733 |
| **IndoBERT-base (3k data, 3 seed)** | **0.905 ± 0.005** | **0.873 ± 0.012** |

Aturan tabel:
- Model terbaik dikasih **bold**
- Kalau model deep learning, tulis rata-rata ± std dari beberapa seed
- Sebutin di caption: angka ini macro F1, dari split mana, rata-rata berapa run

### 5. Analisis

Ini bagian yang bikin laporan kalian beda dari laporan "asal jalan". Isinya:

- Confusion matrix model terbaik, kelas mana yang paling susah
- 3-5 contoh kesalahan, dikelompokin ke kategori
- Ablation (kalau ada): komponen apa yang ngaruh, apa yang ga

Ingat gaya nulisnya dari latihan 5 di notebook 03: **pakai angka, klaim yang didukung bukti, kalau masih dugaan pakai kata "diduga" atau "kemungkinan"**.

### 6. Kesimpulan dan keterbatasan

- 2-3 kalimat kesimpulan
- Keterbatasan: datanya kecil? cuma 1 seed? ga ada hyperparameter tuning? Tulis jujur. Dosen dan reviewer lebih suka keterbatasan yang ditulis jujur daripada klaim yang berlebihan.


## Bagian 4: Kalimat yang sebaiknya dihindari

| Jangan | Lebih baik |
|---|---|
| "Model kami sangat akurat" | "Model kami mendapat macro F1 0,769 pada data uji" |
| "IndoBERT lebih baik dari SVM" | "Pada SmSA, IndoBERT mendapat macro F1 0,873 (rata-rata 3 seed) dibanding 0,769 untuk SVM" |
| "Preprocessing meningkatkan performa" | "Penghapusan stopword menurunkan macro F1 dari 0,769 menjadi 0,712" |
| "Model gagal karena datanya jelek" | "Sebanyak 29 dari 88 data netral salah diprediksi sebagai negatif, sebagian besar mengandung kata 'tidak'" |
| "Hasil kami mengalahkan paper X" (padahal metrik/split beda) | "Hasil ini tidak dapat dibandingkan langsung dengan X karena perbedaan pembagian data" |

Polanya sama: **spesifik, pakai angka, sebutin konteksnya**.
