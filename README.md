# 📌 Cara Menjalankan di Google Colab

Berikut langkah-langkah untuk menjalankan eksperimen Vision Transformer (DeiT, Swin, dan CvT) menggunakan notebook yang ada di repository ini. Seluruh proses dapat dijalankan di Google Colab dengan dukungan GPU.

---

## 🔹 1. Buka Google Colab

Buka halaman berikut:

👉 [https://colab.research.google.com/](https://colab.research.google.com/)

---

## 🔹 2. Clone Repository

Pada sel pertama di Google Colab, jalankan:

```bash
!git clone https://github.com/username/VisionTransformer-Comparison.git
%cd VisionTransformer-Comparison
```

> Ganti `username` dengan username GitHub Anda.

---

## 🔹 3. Install Dependencies

Jalankan perintah berikut untuk menginstall semua library yang dibutuhkan:

```bash
!pip install -r requirements.txt
```

Library yang akan ter-install mencakup:

* PyTorch
* Torchvision
* Transformers
* timm
* scikit-learn
* tqdm
* matplotlib
* numpy

---

## 🔹 4. Aktifkan GPU

Untuk mempercepat proses training:

1. Masuk ke menu **Runtime**
2. Klik **Change runtime type**
3. Pada bagian **Hardware accelerator**, pilih **GPU**
4. Tekan **Save**

Verifikasi apakah GPU aktif dengan menjalankan:

```python
import torch
print("CUDA available:", torch.cuda.is_available())
print("GPU:", torch.cuda.get_device_name(0) if torch.cuda.is_available() else "-")
```

Jika berhasil, output akan menampilkan informasi GPU seperti **Tesla T4**, **L4**, atau model GPU lainnya.

---

## 🔹 5. Buka Notebook Utama

Notebook utama yang digunakan untuk menjalankan seluruh eksperimen berada pada:

```
122140169_JP. Rafi Radiktya Arkan. R. AZ_VisionTransformer.ipynb
```

Jalankan seluruh sel melalui:

👉 **Runtime → Run all**

Notebook ini akan menjalankan seluruh pipeline eksperimen meliputi:

* Load & preprocessing dataset CIFAR-10
* Training tiga model Vision Transformer: **DeiT**, **Swin Transformer**, dan **CvT**
* Evaluasi performa model: akurasi, precision, recall, F1-score
* Pembuatan confusion matrix
* Visualisasi kurva training dan validation (loss & accuracy)
* Perhitungan jumlah parameter & ukuran model
* Perhitungan waktu inferensi & throughput

---

## 🔹 6. (Opsional) Menyimpan Model

Model yang sudah dilatih dapat disimpan ke dalam direktori berikut:

```
checkpoints/
```

Contoh perintah penyimpanan model:

```python
import torch
torch.save(model.state_dict(), "checkpoints/swin_cifar10.pth")
```

---

Notebook telah siap dijalankan dan seluruh hasil eksperimen akan tersimpan secara otomatis di folder `results/` jika struktur repo telah diatur sebagaimana mestinya.