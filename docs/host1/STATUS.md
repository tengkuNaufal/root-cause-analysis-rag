# Status kesiapan Host 1

## Uji terarah setelah pilot kedua — 28 November 2026

API kini memakai prompt `live-10-budget-cli-named` (physical: `live-10-budget-cli-physical`).
Referensi sintaks dipilih berdasarkan setting terukur, dengan pengulangan fakta langsung
di akhir prompt. Bila anggaran hampir habis, hanya salinan pengulangan yang diganti ID;
evidence asli, dokumentasi dan graf tetap dipertahankan. Model tetap memilih diagnosis
dan seluruh argumen perintah; linter dan guard baseline tetap berlaku.

F07/F10/F13/F16/F22/F25 × zero_shot/text_rag/graph_rag: **18/18 diagnosis kelas/router
benar dan pulih oleh agen**, tanpa fallback, job gagal atau proposal ditolak.
Median pemulihan: zero-shot 12,888; text RAG 13,449; graph RAG 14,906 detik.
Target <10 detik 0/18. Ini satu percobaan per cell pada enam lokasi pengembangan,
bukan benchmark resmi atau bukti seluruh lokasi fault sudah berhasil.

Bukti lokal: `data/host2/targeted-v10-20261128T125843Z/results.jsonl` dan `summary.json`.
Percobaan v8/v9 yang gagal tetap tersimpan pada folder `targeted-v8-*`/`targeted-v9-*`.
Baseline akhir lulus enam router dan ping 30/30; API ready/idle. Regresi 63 tes lulus.
Siap melanjutkan pilot ketiga ke folder baru `data/host2/pilot3`, setelah koordinasi
satu operator runner. Review kelompok diperlukan sebelum merge; belum commit/push.

Bagian berikut merupakan status historis sebelum pilot dua host.

Pembaruan 28 November 2026. Panduan dan bukti lengkap: [READINESS.md](READINESS.md).

| Bagian | Status |
|---|---|
| Integrasi | PR #12 monitoring/demo/regex sudah diintegrasikan; commit bertahap di ashkar/host1, tanpa push. |
| Baseline | Retransmit OSPF 1 detik pada 10 interface data, disetujui dan diredeploy. Enam FRR + Vector sehat, ping 120/120, marker 10/10, capture tanpa anomali. |
| API/model | Loopback live 8766, model 11434 dalam tmux, API ready/idle. Model terpin llama3.1:8b, temperature 0, seed 42, num_gpu 20. |
| Diagnosis/perbaikan | Smoke F01–F03 × 4 varian pulih 12/12 tanpa fallback. BGP F16 juga pernah berhasil; seluruh kelas belum diuji live. |
| Target <10 detik | Regex 3/3 lulus (2,018–4,300 dtk). Sesudah optimasi agen 3/9 lulus waktu; median zero-shot 10,056, text RAG 9,566, graph RAG 11,428 detik. Semua smoke akhir memulihkan lab. |
| Executor/monitoring | CLI berbagi lab lock; runner detached dan status held/run diuji. Tidak mengeksekusi diagnosis melalui dua executor. |
| Linter/evaluator | Policy v2 menolak MTU vtysh tidak didukung. Evaluator membaca 12 hasil nyata termasuk rule_based; laporan privat, bukan benchmark resmi. |
| Tes | 362 tes repo + 90 tes Host 1 = 452 lulus. |
| Akses | SSH/Tailscale Windows terpasang/otomatis, TCP22 lokal merespons. Docker user runner aktif atas izin pengguna. Login Tailscale ditunda; SSH dari laptop belum diuji. |
| Pilihan pengguna | Sleep/hibernate AC Never; Windows Update tetap aktif. Akses layar langsung dihentikan, setup aplikasi interaktif diserahkan pengguna. |
| Berikutnya | Optimasi latency agen, autentikasi/uji dua host, review, pilot semua fault/varian, lalu benchmark 600 run. |

Semua token, model, environment, runtime, alamat pribadi dan hasil mesin di-ignore. Ground truth katalog tidak dikirim ke agen. Hasil smoke development tidak menggantikan benchmark resmi.

Optimasi berbatas waktu dan hasil terbaru: [AGENT-OPTIMIZATION.md](AGENT-OPTIMIZATION.md).
