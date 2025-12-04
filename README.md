# Tugas Besar Applied Machine Learning  
## Klasifikasi Kondisi Sekolah Menggunakan Machine Learning (CRISP-DM)

Proyek ini bertujuan untuk memetakan kondisi sekolah berdasarkan data profil sekolah seperti jumlah siswa, jumlah guru, rombel, tenaga kependidikan, dan fasilitas ruang kelas. Proses pembangunan model mengikuti metodologi **CRISP-DM**, mulai dari Business Understanding hingga Deployment.

Model akhir dibangun menggunakan **Random Forest Classifier**, dan aplikasi sederhana dibuat menggunakan **Gradio** sehingga dapat digunakan oleh guru/operator sekolah tanpa keahlian teknis.

---

# 1. Business Understanding
Dalam dunia pendidikan, pemerataan fasilitas dan kualitas sekolah masih menjadi tantangan besar. Data profil sekolah dapat dimanfaatkan untuk:

- Mengidentifikasi sekolah dengan rasio siswa per guru yang tinggi  
- Menemukan sekolah yang kekurangan ruang kelas  
- Mengklasifikasikan kondisi sekolah (baik, sedang, risiko tinggi)  
- Memberikan rekomendasi berbasis data  
 **Tujuan Proyek:**  
Menghasilkan model prediksi kondisi sekolah yang membantu proses pengambilan keputusan di tingkat sekolah maupun dinas pendidikan.

---

# 2. Data Understanding

Dataset yang digunakan: **Dataset_sekolah.xlsx**

### Fitur numerik:
- Jumlah siswa  
- Jumlah guru  
- Rombel  
- Ruang kelas  
- Tenaga kependidikan  

### Fitur kategorikal:
- Kecamatan  
- Nama sekolah  
- Status  

### Feature Engineering:
- Rasio siswa per guru  
- Rasio siswa per ruang kelas  

### Target (Label):
- **0 = Baik**  
- **1 = Sedang**  
- **2 = Risiko Tinggi**

---

# 3. Data Preparation

Langkah-langkah:

- Menghapus duplikat berdasarkan nama sekolah  
- Menangani missing value  
- Mengonversi kolom ke numerik  
- Membuat fitur baru rasio siswa/guru & rasio siswa/kelas  
- Normalisasi (untuk Logistic Regression)  
- Train-test split (80% : 20%)  

Semua proses pembersihan dan persiapan data dilakukan dalam file **tugasbesar.ipynb**.

# 4. Modeling
Model yang digunakan:

### 1. Logistic Regression (Baseline)
- Membutuhkan scaling  
- Digunakan sebagai pembanding  

### 2. Random Forest Classifier (Model Utama)
Dipilih sebagai model final karena:

- Akurasi lebih tinggi  
- Lebih stabil pada data multi-kelas  
- Tidak sensitif terhadap outlier  
- Tidak membutuhkan scaling  

Model akhir disimpan sebagai **model_sekolah_rf.pkl**.

---

# 5. Evaluation

Metode evaluasi:

- Accuracy  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  
- Cross-validation  

Hasil evaluasi menunjukkan bahwa:

- Logistic Regression cukup baik tetapi kurang stabil  
- Random Forest memiliki performa terbaik dan memberikan prediksi paling konsisten  

# 6. Deployment
Aplikasi deployment dibuat menggunakan **Gradio**.

### Input:
- Jumlah siswa  
- Jumlah guru  
- Rombel  
- Ruang kelas  
- Tenaga kependidikan  

### Output:
- Prediksi kategori kondisi sekolah  
- Probabilitas prediksi  
- Rekomendasi tindakan (contoh: penambahan ruang kelas/guru)

Aplikasi dapat dijalankan lokal menggunakan:

```bash
python app.py
