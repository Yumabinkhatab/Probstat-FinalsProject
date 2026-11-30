# Analisis Komparasi dan Korelasi Keterlambatan Penerbangan Berbasis Python (Jalur A — Statistika Inferensial)

Repository ini berisi kode analisis, dokumentasi metodologi, dan hasil pengujian **Proyek Tahap 2 Mata Kuliah Statistika dan Probabilitas (Statistika Inferensial)** Program Studi Teknik Informatika, Politeknik Caltex Riau.

- **Judul Proyek:** Analisis Komparasi dan Korelasi Keterlambatan Penerbangan Berdasarkan Jarak Tempuh dan Fase Keberangkatan Menggunakan Uji Statistika Non-Parametrik Berbasis Python
- **Kelompok:** Kelompok 3 — Kelas 3TIA
  - Aditya Cahyo Oktavian (`2455301008`)
  - Arkan Fawwaz Safii (`2455301031`)
  - Hanif Andika H.P. (`2455301079`)
  - Yuma Wisesa Jigme (`2455301199`)
- **Dosen Pembimbing:** Mona Elviyenti, S.Si., M.Si.
- **Jalur Analisis Terpilih:** **Jalur A (Perbandingan & Korelasi) → Uji Prasyarat Data Mentah → Cabang Uji Non-Parametrik**

---

## Struktur Repository

| File | Deskripsi |
| :--- | :--- |
| `NotebookStatistikaInferensial_JalurA_KLMPK3.ipynb` | Notebook Google Colab utama yang memuat seluruh alur pengujian (Inisialisasi, Tahap 1 EDA, Tahap 2 Uji Prasyarat Data Mentah, hingga Tahap 3 Paket 5 Uji Non-Parametrik + Effect Size + visualisasi). |
| `README.md` | Dokumentasi proyek, ringkasan hasil uji, dan panduan menjalankan ulang notebook di Google Colab. |

> **Catatan Dataset:** Berkas data mentah `3TIA_03_FlightDelay.xlsx` berukuran ~96,7 MB (`1.048.575` baris × `27` kolom) bersumber dari pencatatan *Bureau of Transportation Statistics (BTS)* Amerika Serikat tahun 2018. Karena ukuran berkas mendekati batas file standar GitHub (100 MB), dataset diunggah langsung saat menjalankan notebook di Google Colab.

---

## Fokus 3 Variabel Utama

Setelah pembersihan data (mengeliminasi penerbangan berstatus `CANCELLED == 1`, `DIVERTED == 1`, dan nilai kosong `NaN`), diperoleh **$N = 1.018.813$** observasi bersih. Analisis difokuskan pada **3 variabel utama**:

1. **`ARR_DELAY`** *(menit, Skala Rasio)* — Selisih waktu kedatangan aktual terhadap jadwal resmi. Diturunkan juga menjadi `FAA_DELAYED` (*Nominal biner*: `< 15` menit vs `≥ 15` menit sesuai standar regulasi FAA).
2. **`DEP_DELAY`** *(menit, Skala Rasio)* — Selisih waktu keberangkatan aktual terhadap jadwal resmi. Bersama `ARR_DELAY` membentuk skor selisih berpasangan `DELAY_DIFF = ARR_DELAY - DEP_DELAY`.
3. **`DISTANCE`** *(mil, Skala Rasio)* — Jarak tempuh antar bandara. Diturunkan menjadi `ROUTE_CAT` (*Ordinal*): *Short-Haul* (`< 500` mil), *Medium-Haul* (`500–1.500` mil), dan *Long-Haul* (`> 1.500` mil).

---

## Alur Metodologi (Roadmap Analisis Data TI — Jalur A)

1. **Tahap 1 — Eksplorasi Data (EDA) & Skala Pengukuran:**  
   Pemetaan skala data dan visualisasi sebaran menunjukkan distribusi keterlambatan sangat miring ke kanan (*heavy right-skewed*): `ARR_DELAY` (Mean `3,53` mnt; Median `-7,00` mnt; IQR `23,00` mnt; Skewness `9,07`; Kurtosis `165,03`) dan `DEP_DELAY` (Mean `9,63` mnt; Median `-2,00` mnt; Skewness `10,38`; Kurtosis `199,88`).
2. **Tahap 2 — Uji Prasyarat Data Mentah ($\alpha = 0,05$):**
   - **Normalitas (`scipy.stats.kstest`, dipilih karena $n \ge 50$):** Seluruh variabel mentah (`ARR_DELAY`, `DEP_DELAY`, `DISTANCE`) dan skor selisih berpasangan (`DELAY_DIFF`) menghasilkan `p-value < 0,0001` → **Tidak Berdistribusi Normal**.
   - **Homogenitas (`scipy.stats.levene`):** `W = 0,5187`, `p = 0,5953` (Homogen).
   - Karena syarat normalitas data mentah tidak terpenuhi, alur diarahkan ke **Uji Non-Parametrik**.
3. **Tahap 3 — Eksekusi 5 Uji Non-Parametrik (6 Langkah Baku + Effect Size):**  
   Setiap uji menggunakan taraf signifikansi $\alpha = 0,05$, pelaporan keputusan baku (`Tolak H₀` / `Gagal Menolak H₀`), serta **Effect Size** untuk membedakan signifikansi statistik vs signifikansi praktis pada dataset berukuran > 1 juta baris.

---

## Ringkasan Hasil Pengujian Aktual ($N = 1.018.813$)

| Uji | Jenis & Fungsi Python | Variabel | Statistik Uji | `p-value` | Keputusan ($\alpha = 0,05$) | Effect Size | Interpretasi Praktis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Uji 1** | Kruskal-Wallis (`stats.kruskal`) | `ARR_DELAY` antar `ROUTE_CAT` | $H = 8.239,09$ | `< 0,0001` | **Tolak $H_0$** | $\varepsilon^2 = 0,00809$ | Sangat kecil (Median: Short `-6`, Med `-7`, Long `-10` mnt) |
| **Uji 2** | Wilcoxon (`stats.wilcoxon`) | `DEP_DELAY` vs `ARR_DELAY` | $W = 1,08 \times 10^{11}$ ($Z = -486,63$) | `< 0,0001` | **Tolak $H_0$** | $r = 0,4883$ | **Sedang–Kuat** (`72,93%` penerbangan memangkas delay di udara / *airborne recovery*) |
| **Uji 3** | Mann-Whitney U (`stats.mannwhitneyu`) | `ARR_DELAY`: Short vs Long-Haul | $U = 2,74 \times 10^{10}$ | `< 0,0001` | **Tolak $H_0$** | $r_{rb} = 0,1634$ | Lemah/Kecil (Median `-6` vs `-10` mnt) |
| **Uji 4A** | Spearman (`stats.spearmanr`) | `DISTANCE` ↔ `ARR_DELAY` | $\rho = -0,0893$ | `< 0,0001` | **Tolak $H_0$** | $|\rho| = 0,0893$ | Sangat lemah (negatif tipis) |
| **Uji 4B** | Spearman (`stats.spearmanr`) | `DEP_DELAY` ↔ `ARR_DELAY` | $\rho = +0,6451$ | `< 0,0001` | **Tolak $H_0$** | $|\rho| = 0,6451$ | **Kuat** (pemicu utama delay adalah keterlambatan keberangkatan) |
| **Uji 5** | Chi-Square (`stats.chi2_contingency`) | `ROUTE_CAT` vs `FAA_DELAYED` | $\chi^2 = 708,28$ ($df = 2$) | `< 0,0001` | **Tolak $H_0$** | Cramér's $V = 0,0264$ | Sangat lemah (Terlambat FAA: Short `19,56%`, Med `18,43%`, Long `16,20%`) |

### Temuan Utama
- **Jarak rute bukan pemicu utama keterlambatan:** Meski signifikan secara statistik karena ukuran sampel > 1 juta, efek jarak rute terhadap keterlambatan sangat kecil ($\varepsilon^2 = 0,00809$; $\rho = -0,0893$; $V = 0,0264$). Rute *Long-Haul* justru memiliki median kedatangan tercepat (`-10` menit).
- **Pemulihan waktu di udara terbukti kuat:** Uji Wilcoxon membuktikan `72,93%` penerbangan berhasil memangkas keterlambatan saat di udara ($r = 0,4883$, median selisih `-7` menit).
- **Keterlambatan keberangkatan adalah faktor dominan:** Korelasi Spearman `DEP_DELAY` terhadap `ARR_DELAY` bernilai positif kuat ($\rho = 0,6451$), menegaskan bahwa penanganan bottleneck operasional di bandara keberangkatan adalah prioritas utama.

---

## Cara Menjalankan Notebook di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/) dan pilih **File → Upload notebook** (atau buka langsung dari tab **GitHub** dengan memasukkan URL repository ini).
2. Pilih file `NotebookStatistikaInferensial_JalurA_KLMPK3.ipynb`.
3. Jalankan **`[BLOK 1/9]`** untuk memasang `python-calamine` dan mengimpor seluruh pustaka Python.
4. Jalankan **`[BLOK 2/9]`** lalu unggah file `3TIA_03_FlightDelay.xlsx` melalui tombol **Choose Files** yang muncul (tunggu proses unggah ~96,7 MB mencapai 100%).
5. Jalankan sel-sel berikutnya (**`[BLOK 3/9]`** sampai **`[BLOK 9/9]`**) secara berurutan.

---

## Pustaka Python yang Digunakan

- `pandas` & `python-calamine` — pembacaan cepat berkas Excel skala besar dan pembersihan data.
- `numpy` — komputasi numerik dan perhitungan *Effect Size*.
- `scipy.stats` — pengujian prasyarat (`kstest`, `levene`) dan uji non-parametrik (`kruskal`, `wilcoxon`, `mannwhitneyu`, `spearmanr`, `chi2_contingency`).
- `matplotlib` & `seaborn` — visualisasi distribusi, boxplot, heatmap korelasi, dan grafik batang.
