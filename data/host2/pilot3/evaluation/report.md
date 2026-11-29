# Hasil evaluasi: results.jsonl

Kebijakan attempt: **reject**; 120 cell dari 120 baris, 0 attempt tidak disertakan. Audit pemilihan dan hash sumber: `selection.json`.

> Sebagian respons live lama tidak memiliki model_evidence_ids; pemeriksaan sitasi untuk respons itu hanya memakai manifest, bukan bukti input model.

Halusinasi di sini adalah proxy ID evidence dan topologi perintah; kebenaran faktual penjelasan tetap dinilai melalui rubrik dengan isi evidence.

Diagnosis yang didukung tetap dinilai ketika proposal ditolak API. command_approval_rate menghitung perintah diekspor yang lolos linter client, bukan bukti pemulihan. proposal_rejection_rate dipisahkan menurut lint/guard. Kandidat yang ditahan API tidak tersedia untuk audit halusinasi perintah dari JSONL saja; hash kandidat bukan isi kandidat.

## Proposal dan validasi perintah

| variant | command_approval_rate | proposal_rejection_rate | proposal_lint_rejection_rate | proposal_guard_rejection_rate |
|---|---:|---:|---:|---:|
| zero_shot | 93.3% | 3.3% | 3.3% | 0.0% |
| text_rag | 100.0% | 0.0% | 0.0% | 0.0% |
| graph_rag | 93.3% | 0.0% | 0.0% | 0.0% |
| rule_based | 100.0% | 0.0% | 0.0% | 0.0% |

## Ringkasan per varian

| Varian | Run | Akurasi akar masalah | Ketepatan perintah | Keberhasilan perbaikan | Diagnosis median (s) | Diagnosis p90 (s) | Pemulihan median (s) | Pemulihan p90 (s) | Halusinasi |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| zero_shot | 30 | 96.7% | 93.3% | 100.0% | 10.63 | 12.59 | 13.43 | 17.68 | 0.0% |
| text_rag | 30 | 100.0% | 100.0% | 100.0% | 11.52 | 12.70 | 14.41 | 17.08 | 0.0% |
| graph_rag | 30 | 93.3% | 93.3% | 100.0% | 12.49 | 13.58 | 15.50 | 18.58 | 0.0% |
| rule_based | 30 | 100.0% | 100.0% | 100.0% | 0.30 | 0.31 | 2.27 | 6.01 | 0.0% |

Akurasi = router dan kelas akar masalah cocok dengan ground truth. Ketepatan perintah = lolos linter dan jaringan pulih oleh perintah agen. Keberhasilan perbaikan = pulih oleh perintah agen di antara run yang perintahnya dijalankan (– bila belum ada eksekusi). Pemulihan lewat fallback revert katalog tidak dihitung. Waktu diagnosis = t_diagnosis_done − t_symptom; waktu pemulihan = t_verified − t_symptom, hanya untuk run yang dipulihkan agen.

## Akurasi per kelas fault

| gt_class | zero_shot | text_rag | graph_rag | rule_based |
|---|---:|---:|---:|---:|
| bgp_inbound_filter | 100.0% | 100.0% | 100.0% | 100.0% |
| bgp_missing_network | 100.0% | 100.0% | 100.0% | 100.0% |
| bgp_neighbor_shutdown | 100.0% | 100.0% | 100.0% | 100.0% |
| bgp_wrong_remote_as | 100.0% | 100.0% | 100.0% | 100.0% |
| link_down | 66.7% | 100.0% | 33.3% | 100.0% |
| mtu_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| ospf_area_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| ospf_auth_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| ospf_hello_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| wrong_ip_address | 100.0% | 100.0% | 100.0% | 100.0% |

## Detail

| variant | rca_ci95_low | rca_ci95_high | router_accuracy | class_accuracy | lint_pass_rate | recovery_under_10s | halluc_evidence_rate | halluc_command_rate | agent_error_rate | abstain_rate | incomplete_rate | applied_rate | fallback_revert_rate | conf_when_correct | conf_when_wrong |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| zero_shot | 83.3% | 99.4% | 96.7% | 96.7% | 93.3% | 10.0% | 0.0% | 0.0% | 3.3% | 0.0% | 3.3% | 93.3% | 6.7% | 0.99 | – |
| text_rag | 88.6% | 100.0% | 100.0% | 100.0% | 100.0% | 13.3% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 100.0% | 0.0% | 0.99 | – |
| graph_rag | 78.7% | 98.2% | 93.3% | 93.3% | 93.3% | 6.7% | 0.0% | 0.0% | 6.7% | 0.0% | 6.7% | 93.3% | 6.7% | 0.98 | – |
| rule_based | 88.6% | 100.0% | 100.0% | 100.0% | 100.0% | 96.7% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 100.0% | 0.0% | – | – |

![Waktu diagnosis](boxplot_diagnosis_time.png)

![Waktu pemulihan](boxplot_recovery_time.png)
