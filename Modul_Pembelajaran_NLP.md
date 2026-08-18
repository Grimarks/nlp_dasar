# Modul Pembelajaran: Pemrograman untuk Penelitian NLP

Modul ini disusun sebagai panduan belajar bagi anggota tim riset NLP yang baru memulai. Fokus modul ini bukan sekadar menjalankan kode, tapi memahami alasan di balik setiap langkah. Pemahaman konsep ini penting karena hampir semua pekerjaan riset NLP nantinya adalah variasi dan kombinasi dari dasar-dasar yang dibahas di sini.

Setiap bagian akan menjelaskan apa itu suatu metode, mengapa metode itu dibutuhkan, dan bagaimana metode itu berhubungan dengan metode lain di sekitarnya. Contoh program untuk tiap materi ada di file terpisah agar bisa langsung dipraktikkan.

---

## Modul 1: Text Preprocessing (Prapemrosesan Teks)

Data teks di dunia nyata jarang sekali rapi. Teks yang diambil dari media sosial, ulasan produk, atau dokumen berita biasanya penuh dengan variasi penulisan, singkatan, tanda baca yang tidak konsisten, dan elemen-elemen yang tidak relevan seperti tautan atau tag HTML. Sebelum teks semacam itu bisa diolah oleh model apa pun, ia harus melalui tahap pembersihan dan penyeragaman. Tahap inilah yang disebut text preprocessing.

Penting untuk dipahami sejak awal: kualitas preprocessing sangat memengaruhi kualitas hasil akhir. Model secanggih apa pun akan kesulitan belajar pola yang benar kalau data yang masuk masih berantakan. Prinsip lama di dunia data science, "garbage in, garbage out", berlaku persis di sini.

### 1.1. Text Cleaning dan Normalization

Case folding adalah langkah paling sederhana: mengubah semua huruf menjadi huruf kecil. Alasannya berkaitan dengan cara komputer merepresentasikan teks. Bagi manusia, "Belajar" dan "belajar" jelas kata yang sama. Tapi bagi komputer yang membandingkan teks karakter demi karakter, keduanya adalah dua string yang berbeda. Tanpa case folding, model bisa menganggap dua kata itu sebagai dua fitur yang terpisah, padahal maknanya identik. Ini membuat data menjadi lebih "encer" karena jumlah variasi kata yang sebenarnya sama menjadi lebih banyak dari yang seharusnya.

Pembersihan karakter khusus mencakup penghapusan elemen-elemen yang biasanya tidak membawa informasi semantik yang berguna untuk kebanyakan task NLP, seperti URL, tag HTML, angka, tanda baca, dan emoji. Perlu dicatat bahwa keputusan untuk menghapus elemen ini tidak selalu mutlak. Untuk task tertentu seperti analisis sentimen, emoji justru bisa jadi sinyal yang penting karena membawa muatan emosi. Keputusan preprocessing harus selalu disesuaikan dengan tujuan akhir modelnya, bukan dilakukan secara membabi buta.

Koreksi kata, termasuk penanganan slang dan kesalahan ejaan, menjadi tantangan tersendiri khususnya untuk teks Bahasa Indonesia informal, misalnya di media sosial. Kata seperti "gak", "ga", dan "nggak" semuanya merujuk pada kata baku "tidak", tapi secara tekstual berbeda-beda. Tanpa normalisasi, model harus mempelajari setiap variasi ini secara terpisah, padahal seharusnya cukup mempelajari satu bentuk baku saja. Pendekatan paling umum untuk menangani ini adalah pendekatan berbasis kamus, di mana kita menyiapkan daftar pasangan kata tidak baku dan bentuk bakunya, lalu mengganti tiap kata yang cocok. Untuk kasus yang lebih rumit seperti typo acak, biasanya dipakai algoritma spell-checker yang mengukur kemiripan antar kata, misalnya dengan menghitung jumlah minimal operasi edit (tambah, hapus, ganti huruf) yang diperlukan untuk mengubah satu kata menjadi kata lain.

### 1.2. Tokenization

Tokenization adalah proses memecah teks menjadi satuan-satuan yang lebih kecil, disebut token. Ada dua level yang umum dipakai: tokenisasi kalimat, yang memecah paragraf menjadi daftar kalimat, dan tokenisasi kata, yang memecah kalimat menjadi daftar kata.

Tahap ini terlihat sederhana, tapi sebenarnya penuh dengan kasus khusus yang perlu dipertimbangkan. Bagaimana menangani tanda titik pada singkatan seperti "Dr." atau "dll."? Apakah tanda baca seperti tanda kutip atau tanda hubung dianggap sebagai bagian dari kata atau token terpisah? Untuk Bahasa Indonesia, ada tambahan tantangan seperti kata berulang ("anak-anak") yang idealnya tetap dianggap satu token, bukan dipecah oleh tanda hubungnya. Karena kompleksitas ini, dalam praktiknya kita jarang menulis tokenizer sendiri dari nol dan lebih memilih memakai library yang sudah teruji seperti NLTK.

Tokenization menjadi fondasi untuk hampir semua tahap selanjutnya. Baik pembentukan fitur Bag of Words, penghapusan stopwords, maupun proses stemming, semuanya bekerja di level token, bukan di level kalimat utuh.

### 1.3. Filtering (Stopwords Removal)

Stopwords adalah kata-kata yang muncul sangat sering dalam suatu bahasa tapi umumnya tidak membawa informasi yang membedakan satu dokumen dari dokumen lain, misalnya "yang", "dan", "di", "adalah" dalam Bahasa Indonesia, atau "the", "is", "at" dalam Bahasa Inggris.

Menghapus stopwords bermanfaat karena dua alasan. Pertama, ini mengurangi dimensi data. Semakin sedikit kata unik yang harus diproses model, semakin ringan komputasinya. Kedua, ini membantu model fokus pada kata-kata yang lebih bermakna secara topik atau sentimen, alih-alih "terdistraksi" oleh kata-kata umum yang muncul di hampir semua dokumen.

Namun demikian, penghapusan stopwords bukan langkah yang selalu wajib dilakukan, khususnya kalau kita memakai model berbasis Transformer seperti BERT. Model-model ini justru dilatih dengan memperhatikan konteks penuh suatu kalimat, termasuk kata-kata fungsi seperti "tidak" yang bisa membalik makna kalimat sepenuhnya. Menghapus stopwords secara sembarangan pada input model Transformer justru berisiko menghilangkan informasi penting.

### 1.4. Stemming dan Lemmatization

Kedua teknik ini punya tujuan yang mirip, yaitu menyederhanakan kata berimbuhan menjadi bentuk dasarnya, tapi dengan pendekatan yang berbeda.

Stemming bekerja dengan memotong imbuhan berdasarkan aturan-aturan tertentu, tanpa mempertimbangkan apakah hasilnya merupakan kata yang valid secara kamus. Contohnya, kata "menyapu" bisa diubah menjadi "sapu". Untuk Bahasa Indonesia, proses ini cukup kompleks karena sistem imbuhannya kaya, mencakup awalan, akhiran, sisipan, dan gabungan dari ketiganya sekaligus (misalnya "mempertanggungjawabkan"). Library Sastrawi dibangun khusus untuk menangani kompleksitas morfologi Bahasa Indonesia semacam ini.

Lemmatization bertujuan serupa, tapi hasilnya selalu berupa kata yang valid secara kamus, yang disebut lemma. Prosesnya mempertimbangkan konteks gramatikal kata tersebut, misalnya apakah kata itu berfungsi sebagai kata kerja atau kata benda. Contoh perbedaannya, stemming pada kata "studies" mungkin menghasilkan "studi", sedangkan lemmatization menghasilkan "study", yang merupakan bentuk dasar baku. Perlu diketahui bahwa dukungan lemmatization yang matang untuk Bahasa Indonesia masih terbatas dibanding Bahasa Inggris, sehingga dalam praktik riset NLP Indonesia sehari-hari, stemming jauh lebih sering dipakai.

---

## Modul 2: Metode Representasi Teks (Feature Extraction)

Setelah teks bersih dan terstruktur, langkah berikutnya adalah mengubahnya menjadi representasi numerik, karena pada dasarnya semua model machine learning hanya bisa memproses angka, bukan string. Cara kita merepresentasikan teks sebagai angka ini sangat menentukan seberapa banyak informasi semantik yang bisa "diselamatkan" dan diteruskan ke model.

Modul ini membahas tiga generasi pendekatan representasi teks, dari yang paling sederhana berbasis statistik, ke word embedding yang menangkap makna, sampai ke representasi kontekstual berbasis Transformer yang menjadi standar saat ini.

### 2.1. Metode Tradisional (Statistical Approaches)

Bag of Words adalah representasi paling dasar. Setiap dokumen diubah menjadi vektor yang berisi frekuensi kemunculan tiap kata dari seluruh kosakata (vocabulary) yang ada. Nama "bag" (kantong) mencerminkan sifat utama metode ini: urutan kata sama sekali diabaikan, seolah-olah semua kata dalam dokumen dituang ke dalam satu kantong dan diaduk. Kelemahan utamanya jelas terlihat di sini, karena kalimat "kucing mengejar anjing" dan "anjing mengejar kucing" akan menghasilkan representasi Bag of Words yang identik, padahal maknanya berlawanan.

N-Gram mencoba mengatasi sebagian keterbatasan ini dengan mempertimbangkan urutan kata dalam kelompok kecil, biasanya dua kata (bigram) atau tiga kata (trigram) sekaligus. Dengan begini, frasa seperti "tidak bagus" bisa direpresentasikan sebagai satu fitur utuh, alih-alih terpisah menjadi "tidak" dan "bagus" yang kehilangan informasi negasi di antara keduanya.

TF-IDF adalah penyempurnaan lebih lanjut dari Bag of Words dengan menambahkan pembobotan. Term Frequency mengukur seberapa sering suatu kata muncul di satu dokumen tertentu, sedangkan Inverse Document Frequency mengukur seberapa jarang kata itu muncul di seluruh koleksi dokumen. Kata yang sering muncul di satu dokumen tapi jarang di dokumen lain akan mendapat skor tinggi, karena kata semacam itu cenderung mencirikan topik spesifik dokumen tersebut. Sebaliknya, kata yang muncul di hampir semua dokumen, meskipun frekuensinya tinggi, akan mendapat skor rendah karena tidak banyak membantu membedakan satu dokumen dari dokumen lainnya. Inilah sebabnya TF-IDF umumnya menghasilkan fitur yang lebih informatif dibanding Bag of Words biasa.

### 2.2. Word Embeddings (Static Vectors)

Ketiga metode di atas punya keterbatasan mendasar: mereka memperlakukan setiap kata sebagai entitas yang berdiri sendiri, tanpa memahami hubungan makna antar kata. Bagi Bag of Words maupun TF-IDF, kata "raja" dan "ratu" sama tidak berhubungannya dengan kata "raja" dan "meja".

Word embedding lahir untuk mengatasi keterbatasan ini. Idenya adalah merepresentasikan setiap kata sebagai vektor berdimensi tetap, misalnya seratus angka, di mana posisi vektor dalam ruang tersebut mencerminkan makna kata itu. Kata-kata dengan makna atau penggunaan yang mirip akan memiliki vektor yang saling berdekatan. Yang menarik, hubungan antar konsep pun bisa tertangkap secara aritmetika. Contoh klasik yang sering dikutip adalah operasi vektor("raja") dikurangi vektor("pria") ditambah vektor("wanita") akan menghasilkan vektor yang mendekati vektor("ratu").

Word2Vec adalah model yang mempelajari embedding semacam ini dari data teks besar, berdasarkan prinsip distribusional: kata-kata yang cenderung muncul dalam konteks yang sama biasanya memiliki makna yang berdekatan. Ada dua arsitektur yang dipakai, yaitu CBOW yang menebak kata target dari kata-kata di sekitarnya, dan Skip-Gram yang bekerja sebaliknya, menebak kata-kata di sekitar dari satu kata target.

GloVe adalah pendekatan alternatif yang membangun embedding dari statistik co-occurrence global, yaitu seberapa sering pasangan kata muncul bersama di seluruh korpus, bukan hanya dari jendela konteks lokal seperti Word2Vec. Secara konseptual, GloVe mencoba menggabungkan kekuatan pendekatan berbasis matriks statistik (mirip TF-IDF) dengan kekuatan pendekatan prediktif seperti Word2Vec.

FastText adalah pengembangan dari Word2Vec yang memperlakukan setiap kata sebagai kumpulan sub-kata karakter n-gram, bukan sebagai unit utuh. Kata "belajar" misalnya, ikut dipecah menjadi potongan-potongan kecil seperti "bel", "ela", "laj", dan seterusnya. Manfaat besar dari pendekatan ini adalah kemampuan menangani kata yang tidak pernah muncul di data latih (out-of-vocabulary), karena vektornya tetap bisa dibentuk dari sub-kata penyusunnya. Ini sangat relevan untuk Bahasa Indonesia yang memiliki variasi imbuhan yang kaya.

Meski demikian, ketiga metode di atas disebut sebagai "static embedding" karena satu kata selalu memiliki vektor yang sama, apapun konteks kalimatnya. Ini menjadi masalah untuk kata-kata yang punya makna ganda (ambiguous), misalnya kata "bisa" yang bisa berarti "mampu" atau "racun ular" tergantung konteksnya, tapi tetap direpresentasikan dengan satu vektor yang sama.

### 2.3. Transformer-based Embeddings (Contextual Vectors)

Model berbasis arsitektur Transformer, seperti BERT dan RoBERTa, mengatasi keterbatasan static embedding dengan menghasilkan representasi yang bersifat kontekstual. Artinya, vektor untuk kata yang sama bisa berbeda tergantung kalimat tempat kata itu berada, karena model memperhitungkan seluruh konteks kalimat saat menghasilkan representasinya.

IndoBERT adalah adaptasi arsitektur BERT yang dilatih khusus pada korpus Bahasa Indonesia berskala besar. Ini penting karena model BERT asli dilatih terutama pada teks Bahasa Inggris, sehingga kurang optimal untuk memahami nuansa morfologi dan kosakata Bahasa Indonesia. Untuk riset NLP berbahasa Indonesia, IndoBERT dan variasinya menjadi salah satu pilihan model dasar yang paling umum dipakai sebagai titik awal, baik untuk ekstraksi fitur maupun untuk fine-tuning pada task spesifik.

Secara praktis, kita mengakses model-model Transformer semacam ini melalui library Hugging Face Transformers, yang menyediakan antarmuka terstandarisasi untuk memuat model pretrained, melakukan tokenisasi yang sesuai dengan model tersebut, dan mengekstrak representasi vektornya.

---

## Modul 3: Metode dan Task Utama dalam NLP Khusus Teks

Setelah teks direpresentasikan sebagai vektor, kita bisa menggunakannya untuk menyelesaikan berbagai task NLP. Modul ini membahas tiga kelompok task yang paling umum ditemui dalam riset maupun aplikasi NLP sehari-hari.

### 3.1. Text Classification (Klasifikasi Teks)

Klasifikasi teks adalah task memberi label kategori pada sepotong teks. Dua contoh paling umum adalah analisis sentimen, yang menentukan apakah suatu teks bernada positif, negatif, atau netral, dan deteksi spam atau kategorisasi dokumen, yang mengelompokkan teks ke dalam kategori tertentu.

Untuk membangun model klasifikasi, ada spektrum algoritma yang bisa dipakai. Di ujung yang lebih sederhana ada algoritma klasik seperti Naive Bayes, Logistic Regression, dan Support Vector Machine, yang biasanya dipasangkan dengan representasi fitur seperti TF-IDF. Algoritma-algoritma ini relatif cepat dilatih, mudah diinterpretasi, dan bisa bekerja cukup baik meski dengan data yang tidak terlalu besar.

Di ujung yang lebih kompleks ada pendekatan Deep Learning, seperti LSTM dan GRU, yang mampu menangkap pola sekuensial dalam teks secara lebih baik, dan saat ini pendekatan yang paling umum dipakai adalah fine-tuning model Transformer pretrained seperti BERT atau IndoBERT untuk task klasifikasi spesifik. Pendekatan berbasis Transformer umumnya memberikan akurasi terbaik, tapi membutuhkan data latih dan sumber daya komputasi yang lebih besar dibanding metode klasik.

Pemilihan pendekatan mana yang dipakai biasanya mempertimbangkan trade-off antara akurasi yang dibutuhkan, jumlah data yang tersedia, dan sumber daya komputasi yang dimiliki.

### 3.2. Information Extraction (Ekstraksi Informasi)

Berbeda dengan klasifikasi teks yang memberi label pada keseluruhan teks, ekstraksi informasi bekerja pada level yang lebih granular, yaitu kata per kata dalam suatu kalimat.

POS Tagging (Part-of-Speech Tagging) menentukan kelas kata dari setiap kata dalam kalimat, misalnya apakah kata itu nomina (kata benda), verba (kata kerja), atau adjektiva (kata sifat). Informasi ini penting sebagai fondasi untuk analisis sintaksis lebih lanjut, dan juga sering dipakai sebagai fitur tambahan dalam task NLP lain.

Named Entity Recognition (NER) mengidentifikasi dan mengklasifikasikan entitas-entitas khusus dalam teks, seperti nama orang, nama organisasi, lokasi, atau tanggal. Task ini sangat berguna untuk mengubah teks bebas (unstructured text) menjadi informasi terstruktur yang bisa dimanfaatkan lebih lanjut, misalnya untuk membangun basis data otomatis dari kumpulan artikel berita.

Kedua task ini biasanya dimodelkan sebagai masalah sequence labeling, yaitu memberi label pada setiap token dalam suatu urutan, dengan mempertimbangkan konteks token-token di sekitarnya.

### 3.3. Text Summarization dan Generation

Peringkasan teks terbagi menjadi dua pendekatan besar yang cukup berbeda secara filosofi.

Extractive Summarization membuat ringkasan dengan cara memilih kalimat-kalimat yang dianggap paling penting dari teks asli, tanpa mengubah kata-katanya sama sekali. Pendekatan ini bisa dianalogikan dengan menyorot bagian penting sebuah artikel dengan stabilo, lalu menyusun bagian-bagian yang disorot itu menjadi ringkasan. Salah satu cara sederhana untuk melakukan ini adalah menghitung skor kepentingan tiap kalimat berdasarkan bobot TF-IDF kata-kata penyusunnya, lalu memilih kalimat dengan skor tertinggi.

Abstractive Summarization jauh lebih kompleks, karena model harus menyusun kalimat baru yang merangkum inti teks, mirip cara manusia meringkas suatu bacaan. Ini membutuhkan model generatif berbasis arsitektur Seq2Seq atau Transformer, yang mampu "mengarang" kalimat baru berdasarkan pemahamannya terhadap keseluruhan teks, bukan sekadar menyalin dan memilih potongan teks yang sudah ada. Model semacam ini umumnya jauh lebih sulit dilatih dan membutuhkan data latih dalam jumlah besar, tapi berpotensi menghasilkan ringkasan yang lebih natural dan ringkas dibanding pendekatan extractive.

---

## Modul 4: Metode Evaluasi (Evaluation Metrics)

Membangun model NLP tidak lengkap tanpa cara yang tepat untuk mengukur seberapa baik performanya. Pemilihan metrik evaluasi yang salah bisa membuat kita salah menilai kualitas model, bahkan bisa mengarah pada kesimpulan penelitian yang keliru. Modul ini mengelompokkan metrik evaluasi berdasarkan jenis task yang dievaluasi.

### 4.1. Evaluasi untuk Klasifikasi Teks

Confusion Matrix adalah alat bantu dasar yang membandingkan prediksi model dengan label yang sebenarnya, dipecah menjadi empat kondisi: True Positive, False Positive, True Negative, dan False Negative. Dari keempat komponen inilah semua metrik klasifikasi lainnya diturunkan.

Accuracy mengukur proporsi prediksi yang benar dari keseluruhan data, tapi metrik ini punya kelemahan serius saat berhadapan dengan data yang tidak seimbang (imbalanced data). Bayangkan kasus deteksi spam di mana dari seratus email, hanya lima yang benar-benar spam. Model yang selalu menebak "bukan spam" tanpa pernah benar-benar belajar apa pun akan tetap mendapat accuracy sembilan puluh lima persen, padahal model itu sama sekali tidak berguna.

Di sinilah Precision dan Recall menjadi penting. Precision mengukur, dari semua yang diprediksi positif oleh model, berapa persen yang benar-benar positif, sehingga metrik ini relevan ketika biaya dari false positive tinggi. Recall mengukur, dari semua yang sebenarnya positif, berapa persen yang berhasil ditangkap oleh model, relevan ketika biaya dari false negative tinggi, misalnya dalam kasus deteksi penyakit di mana melewatkan kasus positif jauh lebih berbahaya daripada salah menandai kasus negatif sebagai positif. F1-Score menggabungkan keduanya menjadi satu angka melalui rata-rata harmonis, memberikan gambaran yang lebih seimbang dibanding hanya melihat salah satu dari precision atau recall saja.

### 4.2. Evaluasi untuk Teks Generatif dan Ringkasan

Mengevaluasi hasil teks yang di-generate model, seperti hasil terjemahan mesin atau ringkasan otomatis, jauh lebih sulit dibanding mengevaluasi klasifikasi, karena tidak ada satu jawaban benar yang tunggal. Dua kalimat yang berbeda kata-katanya bisa saja sama-sama benar dan sama-sama baik.

BLEU Score awalnya dirancang untuk mengevaluasi hasil mesin penerjemah, dengan membandingkan kemunculan n-gram pada teks hasil generate terhadap n-gram pada satu atau lebih teks referensi (biasanya terjemahan manusia). Semakin banyak potongan kata yang cocok persis dengan referensi, semakin tinggi skornya. BLEU secara konsep lebih menekankan sisi precision, yaitu dari kata-kata yang dihasilkan model, seberapa banyak yang benar-benar cocok dengan referensi.

ROUGE Score dikembangkan dengan tujuan serupa tapi lebih umum dipakai khusus untuk evaluasi ringkasan. Ada beberapa varian, seperti ROUGE-1 yang mengukur overlap kata tunggal, ROUGE-2 yang mengukur overlap pasangan kata, dan ROUGE-L yang mengukur kesamaan urutan kata terpanjang sehingga lebih toleran terhadap perbedaan susunan kalimat. Berbeda dari BLEU, ROUGE secara konsep lebih menekankan sisi recall, yaitu dari kata-kata di teks referensi, seberapa banyak yang berhasil tertangkap dalam ringkasan yang dihasilkan model.

Penting dipahami bahwa baik BLEU maupun ROUGE pada dasarnya hanya mengukur kemiripan permukaan berdasarkan kecocokan kata, bukan kemiripan makna yang sesungguhnya. Dua kalimat yang maknanya identik tapi memakai kata-kata yang sama sekali berbeda tetap bisa mendapat skor yang rendah pada kedua metrik ini. Karena keterbatasan ini, riset-riset terbaru mulai melengkapi evaluasi dengan metrik berbasis embedding yang lebih memperhatikan kemiripan semantik.

### 4.3. Evaluasi Model Retrieval dan Semantik

Perplexity adalah metrik yang dipakai untuk mengevaluasi model bahasa, yaitu model yang tugasnya memprediksi kata berikutnya dalam suatu urutan. Secara intuitif, perplexity mengukur seberapa "terkejut" model saat melihat urutan kata yang sebenarnya terjadi. Semakin rendah nilai perplexity, semakin baik model itu dalam memprediksi urutan kata yang wajar, karena model tersebut tidak terlalu "terkejut" dengan kata-kata yang muncul.

Cosine Similarity mengukur kemiripan arah antara dua vektor, dengan mengabaikan besar/panjang vektornya, menghasilkan nilai antara minus satu hingga satu, di mana nilai mendekati satu menandakan dua vektor mengarah ke arah yang hampir sama. Di NLP, metrik ini paling umum dipakai untuk mengukur kemiripan makna antar dua teks, dengan cara mengubah kedua teks menjadi vektor terlebih dahulu, baik menggunakan TF-IDF maupun embedding yang lebih canggih, lalu menghitung cosine similarity antar vektor tersebut. Metrik ini menjadi dasar dari banyak aplikasi seperti sistem pencarian dokumen (retrieval) dan deteksi duplikasi teks.

---

## Penutup

Keempat modul di atas membentuk satu alur kerja yang saling berkaitan: data mentah dibersihkan melalui preprocessing, diubah menjadi representasi numerik melalui feature extraction, dipakai untuk menyelesaikan task tertentu, dan hasilnya diukur melalui metrik evaluasi yang sesuai. Memahami keterkaitan antar modul ini jauh lebih penting daripada menghafal detail teknis tiap metode, karena riset NLP pada praktiknya selalu berupa kombinasi dan penyesuaian dari dasar-dasar ini sesuai kebutuhan masalah yang sedang dikerjakan.
