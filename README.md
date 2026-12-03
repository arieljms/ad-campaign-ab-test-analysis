# A/B Test Kampanye Iklan: Apakah Iklan Benar-benar Menaikkan Konversi, dan pada User Mana?

Analisis eksperimen 588.101 user (iklan vs PSA) untuk menjawab pertanyaan tim marketing: **apakah iklan benar-benar menaikkan pembelian, seberapa besar dan seberapa pasti, dan pada user mana efeknya bekerja**.

## Business Problem

Tim marketing perlu memutuskan apakah kampanye iklan dilanjutkan. Membandingkan angka mentah di sini menyesatkan: grup iklan punya **34,3 kali** lebih banyak pembeli daripada grup kontrol, tetapi hanya karena ukurannya **24,0 kali** lebih besar (rasio 96:4). Project ini menguji selisih tingkat konversi dengan uji statistik yang tepat dan memeriksa apakah hasilnya tahan terhadap perbedaan komposisi user. Hasilnya lalu diterjemahkan menjadi **konversi inkremental**, yaitu pembelian yang benar-benar terjadi karena iklan, sebagai dasar keputusan anggaran.

## Dataset & Tools

- **Data:** [Marketing A/B Testing (Kaggle, faviovaz)](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing), lisensi CC0: 588.101 baris × 7 kolom (1 baris = 1 user). Grup `ad` (564.577 user) melihat iklan kampanye. Grup `psa` (23.524 user) adalah kontrol yang melihat *public service announcement* di slot yang sama. Kolom lain: status pembelian, jumlah iklan yang dilihat (`total ads`), serta hari dan jam saat user paling banyak melihat iklan.
- **Tools:** Python (pandas, numpy, scipy, matplotlib)

Dataset dirilis tanpa metadata: platform, tanggal kampanye, biaya iklan, dan cara alokasi grup tidak diketahui. Tidak ada baris yang dibuang dan tidak ada nilai yang ditebak.

## Metodologi

| Tahap | Isi | Hasil |
|---|---|---|
| 1. Cleaning & EDA | Audit kualitas data, ketimpangan dan keseimbangan grup, konversi per exposure, hari, dan jam | [`notebooks/01_cleaning_eda.ipynb`](notebooks/01_cleaning_eda.ipynb) |
| 2. Uji signifikansi A/B | Uji z dua proporsi dan CI, presisi desain (MDE), uji ketahanan, efek per kelompok exposure, konversi inkremental, dan rekomendasi | [`notebooks/02_ab_test_significance.ipynb`](notebooks/02_ab_test_significance.ipynb) |

**Definisi.** *Tingkat konversi* = user yang membeli ÷ semua user di grup. *Selisih* = konversi ad − psa, dalam pp (poin persentase). *Lift* = konversi ad ÷ konversi psa − 1. *Konversi inkremental* = jumlah user ad × selisih. *Exposure* = `total ads`, jumlah iklan yang dilihat user selama kampanye.

**Pilihan metode.**
- **Uji z dua proporsi** (dua arah, α 5%) sebagai uji utama, dengan chi-square sebagai cek silang (χ² = z²). Uji ini tidak mensyaratkan grup berukuran sama, dan jumlah harapan terkecil 593,7 jauh di atas syarat 5.
- **Semua user dipakai.** Memangkas grup ad seukuran psa, cara yang sering dipakai untuk "menyeimbangkan" grup, akan membuang 541.053 user dan membuat CI 51% lebih lebar tanpa manfaat apa pun.
- **Aturan IQR tidak dipakai** untuk nilai ekstrem `total ads`, karena akan membuang 8,85% user yang menyumbang 52,06% pembeli.
- **Efek per exposure diukur sebagai selisih ad vs psa di dalam setiap kelompok**, bukan dari kurva konversi. Konversi grup psa ikut naik dari 0,40% ke 15,50% seiring exposure, jadi exposure terutama mengukur keaktifan user. Ketujuh kelompok diuji dengan koreksi Bonferroni dan Cochran's Q.

## Key Findings

1. **Iklan menaikkan konversi secara signifikan, dari 1,79% ke 2,55%:** selisih +0,77 pp (CI 95% +0,60 sampai +0,94 pp), lift +43,1% (CI +30,0% sampai +57,5%), p-value 1,7 × 10⁻¹³. Setiap 1.000 user yang melihat iklan menghasilkan 7,7 pembelian tambahan.
2. **Hanya 30,1% pembelian grup ad yang terjadi karena iklan**, yaitu 4.343 dari 14.423 (CI 3.360–5.326). Memberi seluruh kredit ke iklan melebih-lebihkan dampaknya **3,3 kali**.
3. **Hasilnya tahan uji.** Setelah komposisi hari dan exposure disetarakan, selisihnya tetap +0,77 sampai +0,79 pp, dan positif di 7 dari 7 hari. Kedua grup sebanding (SMD exposure 0,042; Cramér's V hari 0,020 dan jam 0,018), dan desain 96:4 cukup presisi untuk efek ini (MDE 0,25 pp, efek teramati 3,12 kali MDE).
4. **Efek terkonsentrasi pada user yang melihat 31–200 iklan:** +1,18 pp (31–50), +5,86 pp (51–100), dan +7,04 pp (101–200), ketiganya signifikan setelah koreksi Bonferroni. Zona ini berisi 21,22% user, tetapi menyumbang praktis seluruh 4.436 konversi inkremental. Pada user dengan ≤ 30 iklan (77,77% user) selisihnya mendekati nol, sedangkan pada > 200 iklan data tidak cukup untuk menyimpulkan (CI −4,44 sampai +4,59 pp).
5. **45,91% impression jatuh ke zona tanpa efek terdeteksi**, termasuk 13,18% ke 1,01% user yang melihat lebih dari 200 iklan. Di zona 31–200 iklan, satu konversi inkremental butuh 1.709 impression, 47% lebih sedikit dari rata-rata kampanye (3.227).

## Grafik Utama

![Hasil uji A/B](outputs/02_hasil_uji_ab.png)

![Efek iklan per kelompok exposure](outputs/02_efek_per_exposure.png)

![Sumber konversi inkremental](outputs/02_sumber_konversi_inkremental.png)

Grafik Tahap 1 (ketimpangan grup dan konversi per exposure) juga ada di [`outputs/`](outputs/), beserta contoh data 100 baris ([`ab_test_sample100.csv`](outputs/ab_test_sample100.csv)).

## Business Recommendation

1. **Lanjutkan kampanye, dan nilai untung-ruginya dengan konversi inkremental.** Biaya per konversi inkremental = 3,23 × CPM (biaya per 1.000 impression), karena dibutuhkan 3.227 impression per konversi inkremental. Tambah anggaran hanya bila angka ini di bawah margin per pembelian.
2. **Laporkan konversi inkremental, bukan konversi teratribusi**, dan pertahankan grup kontrol permanen. Tanpa kontrol, laporan akan mengklaim 14.423 pembelian, padahal yang terjadi karena iklan sekitar 4.343.
3. **Uji batas frekuensi (*frequency cap*) secara acak** sebelum memindahkan anggaran, misalnya tanpa batas vs 200 vs 100 iklan per user. Batas 200 iklan saja menghemat 708.495 impression (5,06%) yang saat ini jatuh ke kelompok tanpa efek terdeteksi.
4. **Jangan menambah frekuensi iklan karena kurva "makin banyak iklan, makin banyak pembelian".** Kurva itu juga naik di grup psa, jadi kenaikannya terutama mencerminkan keaktifan user.
5. **Perbaiki desain uji berikutnya**: catat rasio alokasi, tanggal, biaya, dan waktu pembelian, serta pakai kontrol sekitar 10% bila keputusan akan diambil per segmen (MDE turun dari 0,25 pp ke 0,16 pp).

## Limitations

- **Tidak ada metadata eksperimen** (platform, tanggal, cara randomisasi). Alokasi acak adalah **asumsi** yang didukung keseimbangan tiga variabel yang tersedia, bukan fakta terverifikasi. Porsi psa yang tepat 4,0000% mengindikasikan rasio 96:4 memang dirancang.
- **Tidak ada data biaya/ROI**, jadi rekomendasi bicara efektivitas konversi, bukan untung-rugi. Rumus 3,23 × CPM vs margin per pembelian disiapkan supaya tim marketing tinggal mengisinya.
- **Exposure tidak diacak.** Analisis per kelompok exposure menunjukkan **di mana** efek muncul, bukan **mengapa**: belum bisa dibedakan apakah frekuensi iklan yang bekerja atau user yang aktif memang lebih responsif.
- **Kontrolnya PSA, bukan slot kosong**, jadi yang diukur adalah iklan vs PSA. Waktu pembelian juga tidak tercatat, sehingga urutan "melihat iklan lalu membeli" tidak bisa dipastikan.
- **Tanpa tanggal**, variasi efek per hari (+0,14 pp pada Kamis sampai +1,60 pp pada Selasa) belum bisa dibedakan dari kejadian sekali, seperti promo di satu tanggal.
- **Dataset ini populer** di tutorial dan portofolio publik. Nilai tambah project ini ada di kedalaman analisis (uji ketahanan, efek per kelompok exposure, dan penerjemahan ke konversi inkremental), bukan di keunikan data.

## Resume Bullet Point

> Menganalisis A/B test kampanye iklan pada 588.101 user (rasio iklan vs PSA 96:4) dengan Python (pandas, SciPy): membuktikan kenaikan konversi +0,77 pp (lift +43,1%, p-value 1,7 × 10⁻¹³) yang tetap stabil setelah komposisi hari dan exposure disetarakan, menunjukkan hanya 30,1% pembelian grup iklan yang benar-benar terjadi karena iklan (atribusi penuh melebih-lebihkan dampak 3,3 kali), dan menelusuri hampir seluruh konversi inkremental ke user yang melihat 31–200 iklan sebagai dasar desain uji frequency cap dan metrik biaya per konversi inkremental.

## Cara Menjalankan Ulang

1. Unduh `marketing_AB.csv` dari [halaman dataset di Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) ke `data/raw/marketing_AB.csv`.
2. Siapkan Python 3.14:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Jalankan notebook berurutan:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebooks/01_cleaning_eda.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/02_ab_test_significance.ipynb
   ```
   Notebook 01 menulis data olahan ke `data/processed/` (tidak di-commit) dan 2 grafik ke `outputs/`. Notebook 02 menulis 3 grafik dan contoh 100 baris ke `outputs/`.
