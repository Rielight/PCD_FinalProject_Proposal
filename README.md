# Klasifikasi Golongan Kendaraan Jalan Tol Indonesia

Proyek Pengolahan Citra Digital Kelompok 5 untuk mengklasifikasikan kendaraan jalan tol Golongan I–V dari citra CCTV InaTRC. Klasifikasi dilakukan pada *region of interest* (ROI) kendaraan yang diperoleh dari anotasi *bounding box*; deteksi kendaraan dari frame utuh tidak termasuk dalam eksperimen.

## Isi repositori

| Folder | Isi |
|---|---|
| `proposal/` | Proposal penelitian. |
| `dataset/` | Petunjuk sumber dan penempatan dataset InaTRC. Berkas citra dan arsip dataset tidak disimpan di Git. |
| `notebook/` | Notebook baseline dan notebook eksperimen akhir yang dapat dilanjutkan setelah terhenti. |
| `report/` | Tempat laporan akhir. |
| `presentation/` | Tempat bahan presentasi. |

Nama berkas proposal dan notebook dipertahankan seperti aslinya.

## Dataset

Dataset utama adalah [InaTRC: Indonesia Toll Road Vehicle Classification Dataset](https://data.mendeley.com/datasets/kddgphck3b/1), versi 1, DOI [10.17632/kddgphck3b.1](https://doi.org/10.17632/kddgphck3b.1). Dataset menyediakan citra CCTV dan anotasi kendaraan dalam format YOLO. Lihat `dataset/README.md` untuk penempatannya.

## Notebook

- `notebook/Toll Vehicle Clf_Baseline.ipynb`: pipeline HOG dan LightGBM pada pembagian data berkelompok.
- `notebook/Klasifikasi_Golongan_Kendaraan_InaTRC_Resumable.ipynb`: perbandingan 12 konfigurasi fitur dan model dengan tiga fold validasi berkelompok, diikuti pengujian holdout. Notebook ini menyimpan fitur dan hasil tiap fold agar eksekusi dapat dilanjutkan.

Untuk menjalankan notebook eksperimen, unduh dataset terlebih dahulu dan isi variabel `DATA_PATH` dengan lokasi folder dataset atau ZIP jika pencarian otomatis tidak menemukannya. Jalankan notebook dari awal secara berurutan. Hasil otomatis disimpan di `hasil_eksperimen/` dan tidak dilacak oleh Git.

Pada hasil eksekusi yang tersimpan dalam notebook eksperimen, HOG + LBP memperoleh Macro-F1 validasi 0,6258 dan Macro-F1 holdout 0,5963. Hasil tersebut berasal dari pembagian data notebook eksperimen dan tidak dapat dibandingkan langsung dengan skor holdout notebook baseline yang memakai pembagian berbeda.

## Anggota kelompok

| Nama | NIM |
|---|---|
| Gradien Ridholumintu | 25/555306/PA/23271 |
| Eugenia Elvira Inamorata | 25/557119/PA/23404 |
| Muhammad Fathan Romiza | 25/560518/PA/23623 |
| Radistha Kriska Dahana Purusa | 25/561345/PA/23665 |
| Naryama Affan Kuntadi | 25/564501/PA/23776 |
