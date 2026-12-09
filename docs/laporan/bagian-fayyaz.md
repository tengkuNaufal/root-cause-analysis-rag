# Bagian Fayyaz: Metodologi Eksperimen dan Analisis Waktu

Bahan untuk Bab 4 dan subbab 5.4 laporan akhir. Semua angka berasal dari
`data/host2/benchmark-final-01/results.jsonl` dan laporan evaluator di folder `evaluation/` yang sama,
pada tag `benchmark-final-01`.

## 4.1 Katalog fault

Katalog `faults/host1.yaml` berisi 30 fault dari 10 kelas, masing-masing di tiga lokasi berbeda pada lab
`rca`. Pemilihan tiga lokasi per kelas bertujuan agar agen tidak bisa menebak router dari kelasnya saja,
misalnya MTU mismatch muncul di link L12, L34, dan L23 yang melibatkan router berbeda.

| Kelas | Lokasi | Lapisan |
|---|---|---|
| mtu_mismatch | L12, L34, L23 | fisik |
| link_down | L13, L35, L56 | fisik |
| ospf_hello_mismatch | L12, L24, L34 | OSPF |
| ospf_area_mismatch | L13, L24, L23 | OSPF |
| ospf_auth_mismatch | L12, L13, L23 | OSPF |
| bgp_neighbor_shutdown | iBGP r1 ke r4, L35, L56 | BGP |
| bgp_wrong_remote_as | iBGP r2 ke r3, L46, L56 | BGP |
| bgp_inbound_filter | r3 dari r5, r4 dari r6, r5 dari r6 | BGP |
| bgp_missing_network | r1, r5, r6 | BGP |
| wrong_ip_address | L12, L35, L46 | IP |

Setiap fault memuat langkah inject, langkah revert, gejala yang diharapkan, dan ground truth berupa kelas
dan router penyebab. Ground truth hanya dibaca runner dan evaluator, tidak pernah dikirim ke API agen.
Hanya 9 dari 30 fault yang membuat ping gagal. Sisanya tertutup jalur cadangan, sehingga deteksi gejala
tidak bisa mengandalkan ping. Runner menganggap gejala muncul bila ada pemeriksaan lab yang gagal
(link, adjacency OSPF, sesi BGP, ping) atau bila tabel rute ke loopback router lain berbeda dari baseline.

## 4.2 Runner benchmark

`scripts/bench.py` menjalankan satu baris jadwal dari awal sampai lab kembali ke baseline. Seluruh proses
berjalan di Host 1 dan mengakses router lewat `docker exec`. Laptop Host 2 dipakai untuk memantau dan demo
lewat Tailscale dan SSH, sehingga koneksi laptop yang putus tidak memengaruhi benchmark.

Alur satu run:

1. Prasyarat: lab sehat, konfigurasi router sama dengan baseline (hash `show running-config`), dan API
   agen dalam keadaan siap serta tidak sedang memproses job lain.
2. Inject fault, lalu tunggu sampai gejala muncul (batas 70 detik). Waktu ini dicatat sebagai `t_symptom`.
3. Kirim request diagnosis ke API dengan `request_id` unik. Untuk varian `rule_based`, diagnosis dibuat
   lokal oleh pembanding regex tanpa memanggil API.
4. Validasi respons: kecocokan request, label yang konsisten, bentuk perintah, dan setiap evidence di
   manifest diambil ulang untuk dicocokkan identitasnya.
5. Linter memeriksa perintah. Perintah yang ditolak tidak pernah dijalankan.
6. Executor menjalankan perintah agen hanya bila hash perintah sama dengan yang di-lint dan gejala masih
   ada. Perintah dijalankan sebagai argv tanpa shell, berhenti pada perintah pertama yang gagal.
7. Verifikasi: tunggu sampai semua gejala hilang (batas 60 detik). Bila berhasil, run dicatat dipulihkan
   oleh agen.
8. Bila agen tidak memulihkan lab, runner menjalankan revert katalog lalu me-reset router yang
   konfigurasinya berubah dengan `frr-reload.py`. Pemulihan lewat jalur ini dicatat sebagai fallback dan
   tidak dihitung sebagai keberhasilan agen.

Keputusan desain yang menjaga validitas data:

- Runner tidak pernah me-revert fault selama status job di API belum jelas, misalnya respons POST hilang
  atau operator menekan Ctrl+C setelah request terkirim. Baris itu ditahan dengan fault tetap terpasang,
  lalu direkonsiliasi lewat `request_id` saat runner dijalankan ulang. Tanpa aturan ini, agen bisa membaca
  lab yang sudah di-revert dan menghasilkan diagnosis yang tidak sesuai fault.
- Satu lab hanya boleh dipakai satu proses. Runner memegang lock selama berjalan, sehingga demo atau
  benchmark kedua langsung ditolak.
- Hasil ditulis per baris ke JSON Lines bersama jurnal kejadian. Runner yang berhenti bisa dilanjutkan
  dengan perintah yang sama, dan baris yang sudah selesai dilewati.
- Setiap titik waktu disimpan sebagai pasangan UTC dan detik monotonic sejak inject, sehingga durasi tidak
  terpengaruh perubahan jam sistem.

Pada benchmark final, runner selesai normal untuk 600 baris tanpa baris yang ditahan, tanpa completion
unknown, dan tanpa kegagalan pemeriksaan evidence.

## 4.3 Jadwal eksperimen

`data/benchmark_plan.csv` berisi 600 run. Baris 1 sampai 450 adalah 30 fault × 3 varian agen (zero-shot,
text RAG, graph RAG) × 5 trial, diacak dengan seed 42 agar urutan fault dan varian tidak berkorelasi
dengan waktu. Baris 451 sampai 600 adalah 150 run pembanding regex, ditambahkan di belakang supaya urutan
450 baris pertama tidak berubah.

Data pilot (pilot pertama, pilot2, pilot3, dan uji terarah) disimpan di folder terpisah di `data/host2/`
sebagai data pengembangan. Kode agen berubah di antara pilot, sehingga angkanya tidak digabung ke hasil
benchmark final.

## 4.4 Pembanding regex

Slide tugas meminta pembanding berbasis regex. Varian `rule_based` membaca teks dari semua router dalam
satu `docker exec` per router: `ip link`, `ip addr`, status OSPF, ringkasan dan tabel BGP, konfigurasi
bgpd, serta log FRR sejak fault di-inject. Sepuluh aturan dicek dari lapisan fisik ke BGP, karena fault di
lapisan bawah biasanya ikut memunculkan gejala di atasnya. Aturan pertama yang cocok menjadi diagnosis,
lengkap dengan perintah perbaikan dan baris teks yang dikutip sebagai evidence. Hasilnya dibungkus dalam
format yang sama dengan job API, sehingga linter, executor, dan evaluator memperlakukannya sama.

Keterbatasan yang harus disebut bersama hasilnya: aturan ditulis oleh kelompok yang mengetahui 10 kelas
fault di katalog dan diuji pada fault yang sama. Hasil 150/150 adalah batas atas pembanding yang dirancang
khusus untuk katalog ini. Fault di luar 10 pola atau dua fault sekaligus akan salah atau abstain.

## 5.4 Waktu diagnosis, pemulihan, dan target smoke test MTU

Waktu pemulihan diukur dari gejala terdeteksi sampai lab terverifikasi pulih oleh perintah agen, hanya
untuk run yang dipulihkan agen.

| Varian | Diagnosis median | Pemulihan median | Pemulihan p90 |
|---|---:|---:|---:|
| zero_shot | 9,1 s | 11,4 s | 16,0 s |
| text_rag | 9,4 s | 12,4 s | 16,0 s |
| graph_rag | 10,4 s | 12,4 s | 17,0 s |
| rule_based | 0,3 s | 3,1 s | 6,7 s |

Waktu dari perintah selesai diterapkan sampai lab terverifikasi pulih hampir sama untuk semua varian,
median 2,3 sampai 2,6 detik. Artinya, selisih waktu antara varian agen dan regex hampir seluruhnya berasal
dari inferensi model, bukan dari konvergensi jaringan. Detik tambahan graph RAG dibanding zero-shot juga
muncul di tahap diagnosis, sejalan dengan konteks prompt yang lebih panjang.

Slide tugas menetapkan target smoke test MTU di bawah 10 detik. Untuk tiga fault MTU (F01 sampai F03,
masing-masing 5 trial per varian):

| Varian | Lulus < 10 detik | Median |
|---|---:|---:|
| zero_shot | 15/15 | 8,4 s |
| text_rag | 11/15 | 9,4 s |
| graph_rag | 6/15 | 10,3 s |
| rule_based | 15/15 | 2,0 s |

Ketiga varian agen lulus pada 32 dari 45 run MTU. Zero-shot memenuhi target di semua run, sedangkan graph
RAG sering melewati batas karena tambahan sekitar satu detik di tahap diagnosis. Target ini bisa tercapai
setelah dua perubahan selama pengembangan: retransmit interval OSPF diturunkan ke 1 detik, karena
adjacency yang macet di ExStart sebelumnya baru mengirim ulang paket DD setiap 5 detik, dan format keluaran
model untuk penyimpangan fisik dipersingkat.

Bila semua kelas dihitung, hanya 75 dari 450 run agen yang pulih di bawah 10 detik. Pola per kelas jelas:
fault fisik (link down dan MTU) memenuhi target pada 72 dari 85 run, sementara fault konfigurasi OSPF, BGP,
dan alamat IP hampir tidak pernah lulus (3 dari 353 run, median 10 sampai 16 detik). Fault konfigurasi memakai format
keluaran bernama yang lebih panjang, dan perubahan BGP butuh waktu tambahan sampai sesi dan rute terbentuk
kembali. Regex memenuhi target pada 145 dari 150 run.

## Ancaman validitas dari sisi eksperimen

- Model dijalankan dengan temperature 0 dan seed tetap, sehingga lima trial per kombinasi tidak
  independen. Trial lebih banyak mengukur variasi waktu daripada variasi jawaban, walau masih ada variasi
  kecil (F04 zero-shot gagal 4 dari 5 trial).
- Prompt agen memuat panduan untuk 10 kelas yang sama dengan katalog dan membandingkan observasi dengan
  baseline. Hasil belum membuktikan kemampuan menangani fault di luar katalog atau beberapa fault sekaligus.
- Linter dan pemeriksaan proposal di API adalah bagian dari sistem. Angka "dipulihkan agen" adalah hasil
  model ditambah lapisan validasi, bukan model saja.
- Lab berjalan di satu mesin dengan timer protokol yang dipercepat (OSPF hello 1 / dead 4 detik, BGP 3/9
  detik). Waktu deteksi dan konvergensi di jaringan produksi dengan timer default akan lebih lama.
