# Dataset InaTRC

Sumber: [InaTRC: Indonesia Toll Road Vehicle Classification Dataset](https://data.mendeley.com/datasets/kddgphck3b/1), versi 1, DOI [10.17632/kddgphck3b.1](https://doi.org/10.17632/kddgphck3b.1). Dataset ini diterbitkan dengan lisensi CC BY 4.0.

Unduh dataset dari sumber tersebut. Simpan arsip ZIP atau folder hasil ekstraksi di dalam `dataset/` pada komputer lokal. Folder hasil ekstraksi perlu memuat `train/`, `val/`, dan `test/`, masing-masing dengan subfolder `images/` dan `labels/`.

Notebook eksperimen dapat membaca folder atau ZIP. Jika dataset tidak ditemukan otomatis, atur variabel `DATA_PATH` pada sel persiapan notebook ke lokasi folder atau ZIP yang sebenarnya. Berkas dataset asli dikecualikan dari Git melalui `.gitignore`.
