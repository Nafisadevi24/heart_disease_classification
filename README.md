# Heart Disease Prediction App
Aplikasi prediksi penyakit jantung menggunakan (Random Forest Classifier) berbasis Flask.

## Struktur Folder
```
heart-disease-app/
├── templates/
│   └── index.html       ← tampilan website
├── app.py               ← server Flask
├── model_heart.pkl      ← model hasil training (dari Colab)
├── scaler.pkl           ← scaler hasil training (dari Colab)
├── Procfile             
└── requirements.txt     ← library yang dibutuhkan
```

````md
## ⚙️ Cara Menjalankan (via Terminal)

### 1. Buka Terminal
Buka VS Code → Terminal → atau CMD/PowerShell

Masuk ke folder project:
```bash
cd heart-deploy
````

---

### 2. (Opsional) Buat Virtual Environment

Agar library tidak bentrok:

```bash
python -m venv venv
```

Aktifkan environment:

#### Windows:

```bash
venv\Scripts\activate
```

---

### 3. Install Library

Pastikan semua kebutuhan sudah terpasang:

```bash
pip install -r requirements.txt
```

---

### 4. Jalankan Aplikasi Flask

```bash
python app.py
```

Jika berhasil, akan muncul seperti ini:

```text
Running on http://127.0.0.1:5000
```

---

### 5. Buka di Browser

Buka browser (Chrome / Edge), lalu akses:

```text
http://127.0.0.1:5000
```

---


## Catatan Penting
- File `model_heart.pkl` dan `scaler.pkl` HARUS ada di folder ini
- Versi library di `requirements.txt` harus sama dengan yang dipakai di Colab
- Aplikasi ini hanya untuk keperluan akademis, bukan diagnosis medis
