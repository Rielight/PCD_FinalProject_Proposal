# Klasifikasi Golongan Kendaraan Jalan Tol Indonesia

Final project Pengolahan Citra Digital (PCD), Kelompok 5, S-1 Ilmu Komputer UGM.

Proyek ini membandingkan beberapa metode pengolahan citra dan machine learning klasik untuk mengklasifikasikan kendaraan Golongan I–V dari citra CCTV InaTRC. Citra kendaraan diambil dari anotasi bounding box, sehingga eksperimen berfokus pada klasifikasi ROI, bukan deteksi kendaraan.

## Berkas proyek

- [Proposal](proposal/Proposal%20Final%20Project.pdf)
- [Notebook baseline](notebook/Toll%20Vehicle%20Clf_Baseline.ipynb)
- [Notebook eksperimen final](notebook/Klasifikasi_Golongan_Kendaraan_InaTRC_FinalPipeline.ipynb)
- [Laporan akhir](report/)
- [Dataset](dataset/README.md)

## Hasil eksperimen

Kami menguji 12 konfigurasi menggunakan 3-fold grouped cross-validation. Setelah deduplikasi dan pembersihan batas subset, terdapat 26.980 ROI untuk development dan 6.750 ROI untuk holdout.

Konfigurasi dengan Macro-F1 OOF tertinggi adalah HOG lanskap + LBP dengan LightGBM berbobot kelas.

| Metrik | Skor |
| --- | ---: |
| Macro-F1 OOF | 0,6258 |
| Macro-F1 holdout | 0,5963 |
| Balanced accuracy holdout | 0,5669 |
| Akurasi holdout | 0,8637 |

Golongan IV dan V masih sulit dikenali. Recall pada holdout masing-masing sebesar 0,3165 dan 0,1754. Skor notebook baseline tidak dibandingkan langsung karena pembagian datanya berbeda.

## Menjalankan notebook

Unduh [InaTRC versi 1](https://doi.org/10.17632/kddgphck3b.1) dan ikuti petunjuk di folder [dataset](dataset/README.md). Buka notebook eksperimen final, atur `DATA_PATH` ke folder atau ZIP dataset jika diperlukan, lalu jalankan cell secara berurutan.

Notebook menggunakan OpenCV, NumPy, pandas, scikit-image, scikit-learn, LightGBM, matplotlib, joblib, threadpoolctl, dan tqdm. Gunakan lingkungan Linux/WSL atau notebook Linux karena kode menggunakan modul `resource`.

Fitur, model, dan checkpoint disimpan di `hasil_eksperimen/`. Gunakan direktori hasil yang baru apabila dataset atau konfigurasi eksperimen berubah.

## Anggota kelompok

| Nama | NIM |
| --- | --- |
| Gradien Ridholumintu | 25/555306/PA/23271 |
| Eugenia Elvira Inamorata | 25/557119/PA/23404 |
| Muhammad Fathan Romiza | 25/560518/PA/23623 |
| Radistha Kriska Dahana Purusa | 25/561345/PA/23665 |
| Naryama Affan Kuntadi | 25/564501/PA/23776 |
