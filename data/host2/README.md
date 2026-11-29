# Artefak pengujian untuk laporan

Daftar file yang dibagikan beserta ukuran dan SHA-256 tercatat di
`report-artifacts-manifest.json`. Manifest mencakup 74 artefak eksperimen;
README dan manifest sendiri tidak masuk daftar hash. Hasil asli tidak diubah.
`.gitignore` memakai daftar path eksplisit agar run atau debug baru tetap lokal.

## Penggunaan dalam laporan

| Folder | Peran |
|---|---|
| `benchmark-final-01/` | Benchmark final: 30 fault × 4 varian × 5 trial, 600 run. |
| `bench/`, `pilot2/`, `pilot3/` | Pilot pengembangan, masing-masing 120 run. Dipakai untuk menjelaskan perkembangan; jangan digabung ke angka benchmark final. Pilot pertama dan kedua masih memakai agen lama. |
| `targeted-v7-*` hingga `targeted-v10-*` | Pengujian terarah dan iterasi perbaikan. Kegagalan antara tetap disimpan. Ini data pengembangan, bukan evaluasi independen. |
| `pilot-f01/`, `demo/` | Uji satu kasus sebelum pilot dan pemeriksaan aktivasi versi API. |

## Isi yang dibagikan

- `results.jsonl`: respons diagnosis, proposal, evidence metadata, lint, eksekusi,
  fallback, verifikasi dan timing. Pemulihan lewat fallback bukan sukses agen.
- `journal.jsonl`: urutan event dan request/job untuk audit proses serta resume.
- `baseline_configs.json`: hash konfigurasi awal, bukan konfigurasi akses pribadi.
- `baseline_routes.json`: signature rute IPv4 lab untuk pemeriksaan pemulihan.
- `evaluation/` atau `evaluation-comparison/`: metrik CSV, detail per run,
  grafik, laporan dan audit pemilihan attempt. Hash di `selection.json`
  mengikat evaluasi ke file hasil sumber.
- Ringkasan dan CSV perbandingan: bahan bantu penulisan; periksa versi dan
  jumlah trial sebelum membandingkan hasil antarperiode.

Alamat routing, interface dan cuplikan MAC/altname container pada evidence
merupakan observasi lab. Hash sumber evidence adalah referensi audit, bukan
janji bahwa dump internal sumber ikut tersedia di Git. Kandidat proposal yang
ditolak API tetap privat; audit lengkap kandidat memerlukan artefak lokal.

Snapshot mentah `final-check/`, `post-analysis-check/`, `pre-pilot3-check/`,
token, konfigurasi koneksi laptop, log internal API/model, environment dan
seluruh `private/` tetap di-ignore. Jangan memakai `git add -f` untuk folder itu.

Hasil benchmark yang sudah dibagikan dipertahankan sebagai rekaman versi yang
diuji. Perbaikan agen berikutnya memakai versi dan folder eksperimen baru.
