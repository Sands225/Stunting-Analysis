# Pemetaan Risiko dan Proyeksi Stunting di Indonesia sebagai Dasar Penargetan Intervensi Kebijakan Berbasis Machine Learning

**Cyan Academic Competition 2026 — Machine Learning Solution Challenge**

## Tim

**MuakTraining** — Universitas Udayana

- I Made Sandika Wijaya
- I Putu Raditya Dharma Yoga
- I Gde Made Fajar Harry Putra Utama

---

## Ringkasan Proyek

Stunting adalah kondisi gagal tumbuh kronis akibat kekurangan gizi berkepanjangan dan infeksi berulang pada seribu hari pertama kehidupan. Di Indonesia, penanganannya menghadapi ketimpangan antarwilayah yang lebar, sehingga intervensi yang seragam sering tidak efisien.

Proyek ini membangun alur **Machine Learning end-to-end** di tingkat kabupaten/kota yang mencakup:

1. **Pemodelan prediktif** prevalensi stunting dari indikator sosial-ekonomi dan lingkungan.
2. **Pemetaan prioritas wilayah** melalui klastering profil kontribusi faktor (TreeSHAP + KMeans).
3. **Simulasi dampak kebijakan** (*what-if*) untuk daerah berprevalensi tinggi.
4. **Proyeksi prevalensi 2025** tingkat kabupaten/kota dengan interval ketidakpastian.

## Keterkaitan dengan SDGs

| SDG | Kontribusi dalam proyek |
|---|---|
| **Zero Hunger** | Memetakan tingkat keparahan stunting balita per kabupaten/kota dan mengidentifikasi daerah prioritas intervensi |
| **Good Health and Well-Being** | Menelaah keterkaitan kesehatan ibu dan anak, termasuk ASI eksklusif pada studi kasus mikro Jawa Barat |
| **Clean Water and Sanitation** | Mengukur asosiasi perluasan akses sanitasi layak dan air minum layak terhadap prevalensi stunting |

## Sumber Data (Open Data)

| Data | Sumber | Keterangan |
|---|---|---|
| Target prevalensi stunting (`y`) | BKPK Kementerian Kesehatan RI | Publikasi **SSGI** (2021, 2022, 2024) dan **SKI** (2023), tingkat kabupaten/kota |
| Fitur sosial-ekonomi & lingkungan (`X`) | **BPS RI Web API** (2020–2024) | Sanitasi layak, air minum layak, penduduk miskin, rata-rata lama sekolah (RLS), IPM, pengeluaran per kapita |
| Studi kasus mikro | **Open Data Jawa Barat** | 27 kabupaten/kota dengan indikator ASI eksklusif |
| Benchmarking makro | **WHO Global Health Observatory (GHO)** | Perbandingan tren stunting Indonesia dengan negara ASEAN |

## Arsitektur Solusi

Alur kerja terdiri dari **dua jalur pemodelan yang saling melengkapi**:

- **Jalur Model Kebijakan (*Policy Model*)**: memprediksi prevalensi stunting **tanpa** variabel stunting tahun sebelumnya, agar interpretasi TreeSHAP dan simulasi *What-If* berfokus pada faktor yang dapat diintervensi (sanitasi, air minum, kemiskinan, pendidikan, daya beli), bukan inersia historis.
- **Jalur Proyeksi *1-Step-Ahead***: memetakan kondisi aktual tahun berjalan ke prevalensi tahun berikutnya (`X_t → y_{t+1}`). Proyeksi 2025 dihasilkan langsung dari data aktual 2024 tanpa perlu mengekstrapolasi fitur sosial-ekonomi 2025.

### Tahapan di dalam notebook

1. **Setup & pemuatan data** — panel nasional, panel Jawa Barat, dan data WHO ASEAN.
2. **Preprocessing bebas kebocoran** — *temporal split* (train 2021–2023, test 2024), imputasi median hierarkis (provinsi → global) yang dihitung hanya dari data latih.
3. **Eksplorasi data** — tren ASEAN, disparitas antar-region, korelasi mikro Jawa Barat, daerah dengan penurunan tercepat, kuadran IPM vs stunting, dan multikolinearitas fitur BPS.
4. **Benchmark & tuning** — Ridge, Random Forest, LightGBM, XGBoost, dan CatBoost; dievaluasi dengan *temporal split* dan *spatial GroupKFold* antar-provinsi; tuning LightGBM dengan `RandomizedSearchCV`.
5. **Evaluasi ketidakpastian** — interval prediksi 80% (Q10–Q90) dengan regresi kuantil dan analisis residual spasial per region.
6. **Analitik preskriptif** — TreeSHAP global dan lokal, klastering prioritas (KMeans, k=3), dan simulasi *What-If*.
7. **Local Action Card** — rekomendasi per kabupaten berbasis kontribusi SHAP.
8. **Proyeksi 2025** — *backtest* 2023→2024, lalu inferensi 2025 dari data aktual 2024.

## Hasil Utama

| Komponen | Hasil |
|---|---|
| Model kebijakan terpilih | LightGBM — Test 2024: RMSE 5,294 · R² 0,577 |
| Pembanding (Test 2024) | XGBoost RMSE 5,268 (R² 0,581) · CatBoost RMSE 5,338 · Ridge RMSE 6,016 |
| Validasi spasial antar-provinsi | R² 0,31–0,35 (Ridge terbaik, RMSE 6,711) |
| Interval prediksi 80% (2024) | Cakupan empiris 61,9%, rata-rata lebar 9,68 % poin |
| Backtest 1-step-ahead 2023→2024 | RMSE 5,284 · MAE 4,252 · R² 0,536 · cakupan interval 57,6% |
| Proyeksi rata-rata stunting 2025 | 22,71% (2024 aktual) → 22,03% (504 kab/kota; 277 turun, 227 naik/stagnan) |

**Temuan utama:**

- **Ketimpangan geografis:** median stunting 2021–2024 tertinggi di Nusa Tenggara (32,3%) dan Maluku-Papua (29,6%), sekitar dua kali lipat Jawa-Bali (18,8%).
- **Faktor dominan nasional (TreeSHAP):** pengeluaran per kapita, persentase penduduk miskin, efek regional, dan sanitasi layak.
- **Tiga klaster prioritas (2024):**
  - *Prioritas Tinggi* (123 daerah): stunting rata-rata 30,66%, kemiskinan 18,12%, RLS terendah.
  - *Prioritas Menengah* (121 daerah): sanitasi layak paling rendah (70,60%).
  - *Terkendali* (260 daerah): stunting rata-rata 19,06%.
- **Simulasi *What-If* (176 daerah dengan stunting ≥ 25%):** +10% sanitasi layak memberi penurunan tunggal terbesar (−1,29 % poin); kombinasi terpadu mencapai −1,96 % poin.
- **Episentrum risiko 2025:** daftar teratas terkonsentrasi di Papua Barat, NTT, dan Papua (Pegunungan Arfak, Timor Tengah Selatan, Timor Tengah Utara, Sumba Barat Daya).

