# Case Project: Analisis Ulasan Produk E-Commerce Berbahasa Indonesia

## Latar Belakang

Sebuah platform e-commerce lokal ingin memahami bagaimana pelanggan menilai produk-produk yang dijual di toko mereka, dengan cara menganalisis ulasan yang ditulis pelanggan secara otomatis. Sebagai calon peneliti NLP, tugas kalian adalah membangun sebuah alur kerja (pipeline) sederhana yang mampu membersihkan data ulasan, mengubahnya menjadi representasi yang bisa diproses model, mengklasifikasikan sentimennya, mengekstrak informasi penting di dalamnya, dan mengukur seberapa baik hasil kerja sistem yang kalian bangun.

Case project ini sengaja dirancang supaya kalian memakai hampir semua materi dari Modul 1 sampai Modul 4 dalam satu alur kerja yang saling berkaitan, bukan sebagai latihan yang berdiri sendiri-sendiri. Tujuannya bukan sekadar membuat kode berjalan, tapi memastikan kalian paham kenapa setiap langkah dilakukan dan bagaimana satu langkah memengaruhi langkah berikutnya.

## Dataset

Dataset yang dipakai adalah `dataset_ulasan_produk.csv`, berisi dua puluh ulasan produk yang ditulis dengan gaya bahasa informal seperti yang biasa ditemukan di platform e-commerce sungguhan, lengkap dengan singkatan, typo, emoji, tautan, dan tanda baca yang tidak konsisten. Dataset ini punya dua kolom:

- `teks_ulasan`: isi ulasan yang ditulis pelanggan
- `label_sentimen`: label sentimen ulasan tersebut (positif, negatif, atau netral)

Perhatikan bahwa dataset ini sengaja dibuat kecil dan "kotor" agar setiap tahap preprocessing yang kalian pelajari benar-benar teruji, dan agar kalian juga merasakan langsung keterbatasan bekerja dengan data yang jumlahnya sedikit.

## Tugas

Kerjakan tugas-tugas berikut secara berurutan. Setiap tugas dibangun di atas hasil tugas sebelumnya, jadi jangan lompat tahap.

### Tahap 1 — Preprocessing (terkait Modul 1)

1. Muat dataset dan tampilkan lima ulasan pertama beserta labelnya.
2. Bangun fungsi pembersihan teks yang mencakup: case folding, penghapusan URL dan tag HTML, penghapusan emoji, dan normalisasi minimal lima kata slang yang kalian temukan sendiri di dalam dataset (kalian harus membuat kamus slang-nya sendiri berdasarkan data yang ada, bukan menyalin dari contoh yang sudah diberikan sebelumnya).
3. Terapkan tokenisasi kata dan penghapusan stopwords Bahasa Indonesia pada seluruh ulasan.
4. Terapkan stemming pada hasil tokenisasi tersebut.
5. Tampilkan perbandingan satu ulasan sebelum dan sesudah melalui seluruh proses di atas.

Pertanyaan pemahaman yang harus dijawab dalam laporan:
- Ada kata atau frasa dalam dataset ini yang menurut kalian JUSTRU kehilangan makna penting kalau stopwords-nya dihapus atau kalau di-stemming? Berikan contohnya dan jelaskan kenapa.

### Tahap 2 — Feature Extraction (terkait Modul 2)

1. Ubah seluruh ulasan yang sudah bersih menjadi representasi TF-IDF.
2. Tampilkan sepuluh kata dengan skor TF-IDF rata-rata tertinggi di seluruh dataset.
3. Pilih dua ulasan mana pun dari dataset (boleh satu positif dan satu negatif), lalu hitung cosine similarity antara keduanya menggunakan representasi TF-IDF yang sudah dibuat.

Pertanyaan pemahaman yang harus dijawab dalam laporan:
- Apakah nilai cosine similarity yang kalian dapatkan di langkah 3 sesuai dengan dugaan kalian? Kenapa dua ulasan dengan sentimen berlawanan bisa punya nilai similarity tinggi atau rendah — jelaskan berdasarkan kata-kata yang muncul di kedua ulasan tersebut.

### Tahap 3 — NLP Tasks (terkait Modul 3)

1. Bangun model klasifikasi sentimen sederhana menggunakan TF-IDF dan Naive Bayes, dilatih dari delapan belas data pertama pada dataset, lalu diuji pada dua data terakhir.
2. Jalankan Named Entity Recognition pada seluruh ulasan menggunakan pipeline pretrained, lalu kumpulkan semua nama brand/organisasi yang berhasil terdeteksi (misalnya Xiaomi, Samsung, Shopee).
3. Buat satu ringkasan singkat (dua sampai tiga kalimat) yang merangkum keseluruhan isi dataset, menggunakan pendekatan extractive summarization yang sudah dipelajari di Modul 3.

Pertanyaan pemahaman yang harus dijawab dalam laporan:
- Dari hasil NER di langkah 2, apakah ada brand yang seharusnya terdeteksi tapi ternyata terlewat oleh model? Menurut kalian kenapa itu bisa terjadi?

### Tahap 4 — Evaluasi (terkait Modul 4)

1. Dari hasil klasifikasi pada langkah 3.1, hitung accuracy, precision, recall, dan F1-score pada data ujinya.
2. Karena dataset ini kecil dan tidak seimbang antar label (jumlah data positif, negatif, dan netral tidak sama), jelaskan metrik mana yang menurut kalian paling bisa dipercaya untuk mengukur performa model pada kasus ini, dan kenapa.
3. Bandingkan ringkasan hasil buatan kalian sendiri (tulis manual dalam satu atau dua kalimat) dengan ringkasan hasil sistem dari langkah 3.3, lalu hitung skor ROUGE di antara keduanya.

Pertanyaan pemahaman yang harus dijawab dalam laporan:
- Apakah skor ROUGE yang kalian dapatkan mencerminkan kualitas ringkasan yang sesungguhnya menurut penilaian kalian sendiri sebagai manusia? Jika ada perbedaan, jelaskan kenapa metrik ini bisa "meleset" dari penilaian manusia.
