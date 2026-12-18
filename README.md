# Segmentasi Nasabah Bank untuk Strategi Penawaran Deposito

Perbandingan Gower–PAM dan K-Prototypes pada data campuran.
Final Project Unsupervised Machine Learning, S1 Sains Data ITS, Gasal 2026/2027, Kelompok 4.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Violita-archive/fp-usml-kelompok4/blob/main/Kelompok4_FP_USML.ipynb)

## Tujuan Proyek

Membentuk segmen (persona) nasabah bank berdasarkan demografi (`age`, `job`, `marital`, `education`) dan kondisi finansial (`balance`, `housing`, `loan`), sehingga pendekatan penawaran deposito berjangka (produk, pesan, kanal) dapat dibedakan per segmen. Tujuan analisis bersifat deskriptif dan operasional, bukan memprediksi respons kampanye.

Dua pendekatan clustering untuk data campuran dibandingkan pada dataset yang sama:
1. **Gower–PAM**: jarak Gower (education diperlakukan ordinal) dengan algoritme FasterPAM.
2. **K-Prototypes**: numerik distandardisasi z-score, γ diseimbangkan (γ = 1,462) agar kontribusi numerik dan kategorik setara.

## Ringkasan Hasil

| Bukti (k = 4) | Gower–PAM | K-Prototypes |
|---|---|---|
| Indeks internal (di ruang jarak masing-masing) | Silhouette Gower 0,237 | Silhouette K-Prototypes 0,260; elbow jelas di k = 4 |
| Stabilitas bootstrap (rata-rata ARI, B = 30) | 0,710 | 0,717 |
| Jaccard per cluster (minimum) | 0,60 | 0,72 |
| Bobot fitur finansial dalam jarak | ±13% | 50% |

Solusi yang direkomendasikan adalah **K-Prototypes dengan k = 4**, yang menghasilkan empat persona:

| Persona | Porsi | Usia median | Saldo median (EUR) |
|---|---|---|---|
| Keluarga pekerja ber-KPR | 40,5% | 38 | 627 |
| Profesional muda | 25,3% | 34 | 579 |
| Senior menjelang/masa pensiun | 20,6% | 55 | 665 |
| Nasabah saldo minus/nol | 13,6% | 38 | −53 |

Rincian profil, rekomendasi per persona, dan keterbatasan ada di bagian 8–9 notebook.

## Anggota dan Kontribusi

Pengerjaan dilakukan bersama, dengan pembagian fokus sebagai berikut.

| Nama | NRP | Kontribusi |
|---|---|---|
| Violita Karina Putri | 5052241009 | Ide awal dan rumusan masalah, penyusunan notebook (persiapan data, pemodelan, evaluasi), publikasi repositori dan README |
| Aqila Ikhza Kusumawardani | 5052241032 | Ide awal dan rumusan masalah, penyusunan notebook (pemodelan, stabilitas, profil persona) |
| Azizah Adilah | 5052241027 | Desain infografis, penyusunan visual hasil, ikut meninjau notebook |

## Sumber Data

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

- File yang digunakan: `bank.csv` (4.521 baris, sampel 10% dari `bank-full.csv`), disertakan di repositori ini.
- Lisensi CC BY 4.0. Data tidak memuat identitas pribadi nasabah.

### Deskripsi Data

| Keterangan | Nilai |
|---|---|
| Unit observasi | Satu nasabah yang dihubungi kampanye deposito berjangka bank Portugal (2008–2010) |
| Jumlah data | 4.521 baris → 4.311 setelah baris `job`/`education` = "unknown" dihapus (4,6%) |
| Variabel clustering | Numerik: `age`, `balance` (signed log). Kategorik: `job`, `marital`, `education` (ordinal), `housing`, `loan` |
| Variabel profiling | `default` (tidak ikut membentuk cluster) |
| Tidak digunakan | Atribut kampanye (`contact`, `day`, `month`, `duration`, `campaign`, `pdays`, `previous`, `poutcome`) dan label `y` |

## Tautan Notebook

https://github.com/Violita-archive/fp-usml-kelompok4/blob/main/Kelompok4_FP_USML.ipynb

## Isi Repositori

```
├── Kelompok4_FP_USML.ipynb   notebook analisis lengkap beserta output
├── bank.csv                  data
├── requirements.txt          dependensi
└── README.md
```

## Cara Menjalankan

**Cara paling mudah: Google Colab**
1. Klik tombol *Open in Colab* di bagian atas halaman ini.
2. Pilih **Runtime → Run all**, lalu tunggu sampai selesai.

Tidak perlu instal apa pun. Library tambahan (`kmodes` dan `kmedoids`) terpasang otomatis di sel pertama, dan `bank.csv` akan diunduh sendiri dari UCI kalau belum ada.

**Kalau mau dijalankan di laptop sendiri** (Python 3.12–3.13)
```bash
git clone https://github.com/Violita-archive/fp-usml-kelompok4.git
cd fp-usml-kelompok4
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Mac/Linux
pip install -r requirements.txt
```
Setelah itu buka `Kelompok4_FP_USML.ipynb` di Jupyter atau VS Code, pilih kernel `.venv`, lalu jalankan semua sel dari atas. Pastikan `bank.csv` ada di folder yang sama dengan notebook.

Seluruh notebook butuh sekitar 25–40 menit. Bagian yang paling lama adalah uji stabilitas bootstrap (bagian 5), jadi wajar kalau terlihat lama di situ.

## Deklarasi Penggunaan AI

- **Alat AI:** Claude (Anthropic) dan Gemini (Google).
- **Tujuan penggunaan:** Claude digunakan untuk membantu mengoreksi kode, menelusuri galat, menyusun draf README, dan merapikan infografis (menyamakan warna cluster, memperbaiki teks). Gemini digunakan sebagai referensi tata letak visual infografis.
- **Bagian yang dibantu:** kode pada notebook, README, dan perbaikan akhir infografis (Claude); rancangan tampilan infografis (Gemini).
- **Verifikasi oleh tim:** kode hasil koreksi dijalankan ulang dan output-nya diperiksa tim; seluruh angka pada infografis dicocokkan dengan output notebook; isi README dan interpretasi infografis ditinjau dan disetujui tim.

*Tim bertanggung jawab atas seluruh kode, analisis, visualisasi, dan kesimpulan yang dikumpulkan.*
