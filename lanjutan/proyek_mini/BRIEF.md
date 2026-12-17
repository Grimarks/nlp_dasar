# Proyek Mini: Ulangi Sendiri dari Nol

Di materi dan latihan 01-08 kalian dituntun. Sekarang giliran kalian ngerjain sendiri, pakai dataset pilihan sendiri. Anggap ini latihan sebelum dikasih topik penelitian beneran sama dosen.

**Waktu:** 1-2 minggu
**Dikerjain:** sendiri atau berdua
**Hasil akhir:** 1 notebook + 1 laporan (format di `09_baca_paper_dan_nulis_laporan.md`) + presentasi 10 menit


## Langkah 1: Pilih dataset

Syaratnya:

- Teks bahasa Indonesia (boleh campur bahasa daerah atau Inggris, asal mayoritas Indonesia)
- Task **klasifikasi teks** (sentimen, emosi, kategori berita, deteksi hoaks, deteksi ujaran kebencian, dll)
- Minimal **2.000 data**
- Bukan SmSA (itu udah dipakai di materi)

Tempat nyari:

- **Kaggle** (kaggle.com/datasets). Coba kata kunci: `indonesian sentiment`, `indonesian twitter`, `ulasan`, `berita indonesia`, `hoax indonesia`, `hate speech indonesia`
- **Hugging Face** (huggingface.co/datasets). Filter bahasa: Indonesian, task: text classification
- **IndoNLU** repo yang sama dengan SmSA, ada task lain kayak EmoT (emosi dari Twitter) atau CASA (aspek ulasan mobil)
- **NusaX** (github.com/IndoNLP/nusax), sentimen dalam bahasa Indonesia dan beberapa bahasa daerah

### Checklist sebelum milih (wajib dicek semua)

Dataset dari Kaggle kualitasnya beda-beda banget. Sebelum mulai, cek ini dulu:

- [ ] **Lisensinya jelas?** Lihat di halaman dataset. Kalau ga ada lisensinya sama sekali, hati-hati kalau mau dipakai buat publikasi.
- [ ] **Sumber datanya dijelasin?** Diambil dari mana, kapan, gimana caranya.
- [ ] **Labelnya dibikin gimana?** Dilabel manual sama manusia? Pakai aturan otomatis (misal dari rating bintang, atau dari emoji)? Kalau otomatis, labelnya bisa banyak noise-nya.
- [ ] **Ada split train/test resmi?** Kalau ada, pakai itu. Kalau ga ada, kalian bikin sendiri (lihat langkah 2).
- [ ] **Buka datanya, baca 20-30 baris acak.** Teksnya masuk akal? Labelnya kelihatan bener?
- [ ] **Ada paper yang pakai dataset ini?** Ga wajib, tapi kalau ada, kalian bisa bandingin hasil.

Kalau 2 atau lebih dari checklist ini jawabannya "ga" atau "ga jelas", mending cari dataset lain.


## Langkah 2: Kerjain

Ikutin alur latihan 01-08. Minimal harus ada:

**Kenalan sama data** (kayak latihan 01)
- Distribusi label per split
- Panjang teks per label
- Duplikat, dan overlap antar split
- Baca minimal 30 data manual, catat temuan

Kalau ga ada split resmi, bikin sendiri **sebelum** ngapa-ngapain:

```python
from sklearn.model_selection import train_test_split

train, sisa = train_test_split(df, test_size=0.2, stratify=df["label"], random_state=42)
valid, test = train_test_split(sisa, test_size=0.5, stratify=sisa["label"], random_state=42)
```

Hapus duplikat dulu sebelum split, biar teks yang sama ga nyebar ke train dan test.

**Baseline dan eksperimen** (kayak latihan 02)
- Majority baseline
- Minimal 3 model klasik (NB, LogReg, SVM), pakai Pipeline
- Tabel hasil di valid
- Cross-validation buat model terbaik

**Error analysis dan ablation** (kayak latihan 03)
- Confusion matrix
- Kelompokin minimal 10 kesalahan ke kategori
- Minimal 1 ablation (misal: dengan vs tanpa stopword, dengan vs tanpa stemming, unigram vs bigram)

**Model pretrained** (kayak latihan 05)
- Fine-tune IndoBERT (boleh pakai subset kalau datanya besar)
- Minimal 2 seed

**Otak-atik** (kayak latihan 06-08)
- Model klasik: minimal 2 tombol (misalnya `C` dan satu tombol vectorizer), tampilkan skor train dan valid biar kelihatan underfit/overfit
- IndoBERT: minimal learning rate (2 nilai selain bawaan). Kalau sempat, tambah satu tombol lain (`max_length` atau freezing)
- LSTM boleh di-skip kalau waktunya mepet
- Tulis tombol mana yang ngaruh dan mana yang ga, bandingin sama selisih antar seed

**Test set dibuka sekali di akhir.**


## Langkah 3: Laporan dan presentasi

Laporan pakai format di `09_baca_paper_dan_nulis_laporan.md` bagian 3.

Presentasi 10 menit, kira-kira:
- 2 menit: dataset dan temuan waktu ngecek data
- 3 menit: tabel hasil
- 4 menit: error analysis, ini bagian paling penting
- 1 menit: kesimpulan dan keterbatasan


## Penilaian

Yang dinilai bukan skornya tinggi atau ga. Dataset yang susah wajar skornya rendah.

| Aspek | Bobot | Yang dicari |
|---|---|---|
| Pengecekan data | 20% | Temuan konkret, bukan cuma `df.head()` |
| Kejujuran eksperimen | 25% | Ada baseline, test ga diintip, split bener, ga bocor |
| Error analysis | 25% | Kesalahan dikelompokin, ada penjelasan yang masuk akal |
| Laporan | 20% | Pakai angka, klaim didukung bukti, keterbatasan ditulis |
| Kode | 10% | Bisa di-run ulang dari atas sampai bawah tanpa error, ada seed |


## Kesalahan yang sering kejadian

Dari pengalaman, ini yang paling sering bikin proyek kayak gini salah:

1. **Fit vectorizer di semua data** sebelum split. Pakai Pipeline biar aman.
2. **Ngutak-atik model sambil lihat skor test.** Pakai valid.
3. **Cuma laporin accuracy** di data yang ga seimbang.
4. **Split setelah augmentasi atau setelah oversampling.** Data sintetis dari satu contoh bisa nyebar ke train dan test. Oversampling cuma boleh di train.
5. **Duplikat ga dihapus**, terus teks yang sama ada di train dan test. Skornya jadi kelihatan bagus banget, padahal model cuma ngehafal.
6. **Ngebandingin sama paper padahal metriknya beda** (paper pakai weighted F1, kalian pakai macro F1).
