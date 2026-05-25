# MauBaik AI Quran Dataset

## 📝 Deskripsi
Repository ini digunakan untuk proses seleksi dan pengujian peserta magang / PKL dalam pengembangan AI Murojaah pada aplikasi **MauBaik**.

Fokus utama tugas ini adalah membuat dataset audio Al-Qur’an yang rapi, konsisten, dan siap digunakan untuk training AI pengenalan suara Qur’an.

Dataset akan digunakan untuk:
- 🎙️ **AI Deteksi Ayat**
- 📈 **AI Evaluasi Hafalan**
- 📊 **AI Penilaian Kelancaran**
- ✏️ **AI Koreksi Bacaan Qur’an**
- 🚀 **Pengembangan sistem seperti Tarteel AI**

---

## 🎯 Tujuan Tes
Peserta diminta membuat dataset audio Qur’an sesuai standar teknis yang telah ditentukan.

Penilaian difokuskan pada:
1. Ketelitian
2. Konsistensi
3. Kualitas audio
4. Struktur data
5. Kemampuan mengikuti instruksi teknis

---

## 🛠️ Requirement Utama

### 1. Minimal Dataset
Peserta **WAJIB** mengumpulkan:
* **Minimal:** 50 suara berbeda
* **Target ideal:** 100 suara berbeda

Setiap orang wajib merekam:
* Surah Al-Fatihah
* Surah Al-Ikhlas
* Surah An-Nas

### 2. Format Audio
| Requirement | Value |
| :--- | :--- |
| **Format** | WAV |
| **Sample Rate** | 16000 Hz |
| **Channel** | Mono |
| **Noise** | Minimal |
| **Musik** | Tidak boleh |
| **Echo** | Minimal |
| **Recording** | Suara asli manusia |

### 3. Ketentuan Recording
> [!IMPORTANT]
> **Wajib:**
> - 1 file audio = 1 ayat
> - Suara jelas
> - Tidak terpotong
> - Tidak terlalu kecil
> - Tidak clipping / pecah
> - Tidak menggunakan AI voice / TTS

> [!CAUTION]
> **Dilarang:**
> - Mengambil audio dari YouTube
> - Menggunakan dataset publik
> - Copy dataset internet
> - Menggunakan suara AI
> - Menggabungkan banyak ayat dalam 1 file

---

## 📁 Struktur Folder
Gunakan struktur berikut untuk pengorganisasian file:

```text
dataset/
│
├── speaker_001/
│   ├── al-fatihah/
│   │   ├── ayat_1.wav
│   │   ├── ayat_2.wav
│   │   └── ...
│   │
│   ├── al-ikhlas/
│   │   └── ...
│   │
│   └── an-nas/
│       └── ...
│
├── speaker_002/
│   └── ...
│
└── metadata.json
```

---

## 📄 Metadata
Peserta wajib membuat file `metadata.json` pada root folder dataset.

**Contoh Format `metadata.json`:**
```json
[
  {
    "speaker_id": "speaker_001",
    "surah": "Al-Fatihah",
    "ayat": 1,
    "text": "بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ",
    "audio": "speaker_001/al-fatihah/ayat_1.wav"
  }
]
```

---

## 🗣️ Variasi Suara
Dataset harus memiliki variasi yang representatif dari pengguna nyata:
* **Usia**
* **Karakter suara**
* **Kecepatan membaca**
* **Kualitas microphone**

> **Tujuan:** Agar AI dapat memahami berbagai pola suara pengguna nyata.

### 🌟 Kriteria Audio Bagus
Audio dianggap baik jika:
- Suara jelas
- Minim noise
- Stabil
- Tidak terlalu pelan
- Tidak over volume (tidak pecah/clipping)
- Mudah dikenali oleh *speech recognition*

---

## 🧪 Pengujian & Akurasi Hasil Test (Penting!)
Dataset ini **tidak hanya dikumpulkan**, melainkan akan diuji langsung menggunakan pipeline AI MauBaik (*Whisper AI*, *Levenshtein Similarity*, dan *Arabic Text Matching*). Oleh karena itu, **akurasi hasil pengujian harus tinggi dan valid**.

Harap perhatikan aspek teknis berikut agar hasil pengujian akurat:
1. **Dampak Kebisingan (Noise & Echo):** Audio dengan kebisingan latar belakang, dengungan, atau gema akan merusak proses transkripsi Whisper AI, sehingga menurunkan skor akurasi kecocokan teks secara drastis. Lakukan *noise reduction/preprocessing* jika diperlukan.
2. **Sinkronisasi Metadata:** Pastikan teks Arab di `metadata.json` **sama persis** dengan ayat yang dibacakan di audio. Selisih satu huruf atau kata akan langsung menurunkan nilai *Levenshtein Similarity* (Arabic Text Matching).
3. **Text Normalization (Normalisasi Teks Arab):** Sistem pengujian akan melakukan normalisasi teks (misalnya menghapus harakat, tashkih, tatweel, dan tanda baca khusus) untuk menghitung tingkat kecocokan murni. Pastikan penulisan teks Arab di metadata Anda rapi dan valid.
4. **Zero-Clipping & Jeda Audio:** Potong jeda sunyi (*silence trimming*) yang terlalu panjang di awal dan akhir rekaman. Suara yang pecah (*clipping*) atau jeda kosong yang lama dapat mengacaukan performa *Ayah Detection System*.

> [!TIP]
> **Rekomendasi:** Peserta sangat disarankan membuat **script validator / uji coba mandiri** (seperti melakukan transkripsi uji coba mandiri menggunakan Whisper lokal atau API) untuk mengetes sampel audio mereka sendiri guna memastikan tingkat akurasi transkripsi mencapai hasil optimal sebelum diserahkan.

---

## 📊 Penilaian
| Aspek | Bobot |
| :--- | :--- |
| Kualitas audio | 30% |
| Struktur dataset | 20% |
| Konsistensi format | 20% |
| Metadata | 15% |
| Kerapihan repository | 15% |

### ⚡ Bonus Point
Nilai tambahan diberikan jika peserta:
- [ ] Membuat preprocessing audio
- [ ] Membuat noise reduction
- [ ] Membuat validator dataset
- [ ] Membuat auto rename tools
- [ ] Membuat script preprocessing dataset

---

## 💻 Tech Stack AI MauBaik
Sistem AI MauBaik dibangun menggunakan teknologi berikut:
- **Flutter** (Frontend)
- **Whisper AI** & **Speech Recognition**
- **Audio Processing**
- **Levenshtein Similarity** & **Arabic Text Matching**
- **Ayah Detection System**

---

## 📩 Cara Pengumpulan
1. Upload hasil pekerjaan ke repository GitHub dengan format nama:
   `nama-peserta-dataset-quran`
2. Kirimkan detail berikut:
   * Link repository GitHub
   * Screenshot struktur folder
   * Jumlah total audio
   * Contoh recording terbaik

---

## 📌 Notes
Dataset ini akan digunakan langsung untuk pengembangan sistem AI Qur’an pada aplikasi **MauBaik**. Oleh karena itu, **kualitas, konsistensi, dan struktur data** sangat diperhatikan.

---

## 📅 Deadline
Tugas kelompok ini wajib dikumpulkan paling lambat pada:
📅 **Senin, 8 Juni 2026**
⏰ **Pukul 23:59 WIB**

*Catatan: Tidak ada perpanjangan waktu. Pastikan seluruh pipeline pengujian, pembersihan audio (noise reduction), dan penggabungan metadata kelompok sudah diuji secara menyeluruh sebelum batas waktu.*
