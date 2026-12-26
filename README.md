# Deteksi Pohon Kelapa Sawit Menggunakan YOLOv8

Proyek *object detection* untuk mendeteksi dan menemukan objek pohon kelapa sawit pada citra menggunakan model YOLOv8.

## Gambaran Umum Proyek

- Mendeteksi satu kategori objek, yaitu pohon kelapa sawit.
- Memeriksa anotasi dan konsistensi dataset.
- Melakukan augmentasi citra hanya pada data training.
- Melatih model YOLOv8s dan mengevaluasi performanya menggunakan Precision, Recall, mAP@50, dan mAP@50-95.

## Teknologi yang Digunakan

- Python
- Ultralytics YOLOv8
- PyTorch
- OpenCV
- Albumentations
- Roboflow
- Google Colab

## Struktur Repository

```text
palm-tree-detection-yolov8/
├── notebooks/
│   └── palm-tree-detection-yolov8.ipynb
├── results/
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

Dataset diunduh dari Roboflow saat notebook dijalankan. Notebook akan meminta API Key Roboflow secara interaktif. Pastikan API Key dan kredensial lainnya tidak dimasukkan ke dalam repository.

Informasi dataset:
- Workspace: `capstone-djnls`
- Project: `deteksi-pohon-sawit-8tmgy`
- Versi: `5`
- Format ekspor: YOLOv8

**Catatan:** Akses dataset mungkin memerlukan izin dari pemilik dataset.

## Konfigurasi Pelatihan Model

| Parameter | Nilai |
|---|---:|
| Model | `yolov8s.pt` |
| Epochs | 45 |
| Batch Size | 16 |
| Image Size | 640 |
| Random Seed | 42 |
| Pembagian Train/Validation | 80% / 20% dari data training asli |

## Metodologi

Notebook membagi gambar asli ke dalam subset training dan validation sebelum proses augmentasi dilakukan. Augmentasi hanya diterapkan pada subset training untuk mengurangi risiko *data leakage*.

Notebook ini merupakan alur kerja yang telah dirapikan dan disusun agar eksperimen dapat direproduksi berdasarkan notebook sumber yang diberikan.

Jalankan notebook dari awal hingga akhir untuk menghasilkan metrik evaluasi terbaru. Metrik yang ditampilkan pada notebook sumber sebelumnya tidak boleh dianggap sebagai hasil dari alur kerja yang telah diperbarui sebelum eksperimen dijalankan kembali.

## Cara Menjalankan Proyek

1. Buka file `notebooks/palm-tree-detection-yolov8.ipynb` melalui Google Colab.
2. Pilih runtime yang tersedia (disarankan menggunakan GPU).
3. Jalankan sel instalasi dan konfigurasi.
4. Masukkan API Key Roboflow milik sendiri ketika diminta.
5. Jalankan seluruh sel berikutnya secara berurutan.
6. Unggah gambar uji pada bagian inferensi untuk mencoba deteksi pohon kelapa sawit.

## Hasil dan Evaluasi

Simpan hasil eksperimen yang telah dijalankan ulang ke dalam direktori `results/`, seperti:

- Gambar hasil deteksi pohon kelapa sawit.
- Confusion matrix.
- Grafik hasil pelatihan model.
- Ringkasan metrik evaluasi.

Hindari mengunggah seluruh dataset atau file bobot model berukuran besar tanpa alasan yang jelas. Pastikan juga ukuran file dan ketentuan lisensinya telah diperiksa.

## Penulis

**Tommy Andrian**
