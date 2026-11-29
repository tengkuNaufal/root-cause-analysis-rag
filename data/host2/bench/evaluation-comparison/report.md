# Hasil evaluasi: results.jsonl

Kebijakan attempt: **reject**; 120 cell dari 120 baris, 0 attempt tidak disertakan. Audit pemilihan dan hash sumber: `selection.json`.

> Sebagian respons live lama tidak memiliki model_evidence_ids; pemeriksaan sitasi untuk respons itu hanya memakai manifest, bukan bukti input model.

Halusinasi di sini adalah proxy ID evidence dan topologi perintah; kebenaran faktual penjelasan tetap dinilai melalui rubrik dengan isi evidence.

Diagnosis yang didukung tetap dinilai ketika proposal ditolak API. command_approval_rate menghitung perintah diekspor yang lolos linter client, bukan bukti pemulihan. proposal_rejection_rate dipisahkan menurut lint/guard. Kandidat yang ditahan API tidak tersedia untuk audit halusinasi perintah dari JSONL saja; hash kandidat bukan isi kandidat.

## Proposal dan validasi perintah

| variant | command_approval_rate | proposal_rejection_rate | proposal_lint_rejection_rate | proposal_guard_rejection_rate |
|---|---:|---:|---:|---:|
| zero_shot | 26.7% | 0.0% | 0.0% | 0.0% |
| text_rag | 43.3% | 0.0% | 0.0% | 0.0% |
| graph_rag | 30.0% | 0.0% | 0.0% | 0.0% |
| rule_based | 100.0% | 0.0% | 0.0% | 0.0% |

## Ringkasan per varian

| Varian | Run | Akurasi akar masalah | Ketepatan perintah | Keberhasilan perbaikan | Diagnosis median (s) | Diagnosis p90 (s) | Pemulihan median (s) | Pemulihan p90 (s) | Halusinasi |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| zero_shot | 30 | 26.7% | 16.7% | 62.5% | 8.50 | 10.44 | 11.53 | 11.98 | 0.0% |
| text_rag | 30 | 43.3% | 20.0% | 46.2% | 9.49 | 10.66 | 11.62 | 14.49 | 0.0% |
| graph_rag | 30 | 30.0% | 13.3% | 44.4% | 9.98 | 12.58 | 11.01 | 12.90 | 0.0% |
| rule_based | 30 | 100.0% | 100.0% | 100.0% | 0.21 | 0.23 | 3.16 | 6.80 | 0.0% |

Akurasi = router dan kelas akar masalah cocok dengan ground truth. Ketepatan perintah = lolos linter dan jaringan pulih oleh perintah agen. Keberhasilan perbaikan = pulih oleh perintah agen di antara run yang perintahnya dijalankan (– bila belum ada eksekusi). Pemulihan lewat fallback revert katalog tidak dihitung. Waktu diagnosis = t_diagnosis_done − t_symptom; waktu pemulihan = t_verified − t_symptom, hanya untuk run yang dipulihkan agen.

## Akurasi per kelas fault

| gt_class | zero_shot | text_rag | graph_rag | rule_based |
|---|---:|---:|---:|---:|
| bgp_inbound_filter | 0.0% | 0.0% | 0.0% | 100.0% |
| bgp_missing_network | 0.0% | 0.0% | 0.0% | 100.0% |
| bgp_neighbor_shutdown | 100.0% | 100.0% | 33.3% | 100.0% |
| bgp_wrong_remote_as | 0.0% | 0.0% | 0.0% | 100.0% |
| link_down | 0.0% | 33.3% | 33.3% | 100.0% |
| mtu_mismatch | 66.7% | 100.0% | 100.0% | 100.0% |
| ospf_area_mismatch | 100.0% | 100.0% | 66.7% | 100.0% |
| ospf_auth_mismatch | 0.0% | 100.0% | 66.7% | 100.0% |
| ospf_hello_mismatch | 0.0% | 0.0% | 0.0% | 100.0% |
| wrong_ip_address | 0.0% | 0.0% | 0.0% | 100.0% |

## Detail

| variant | rca_ci95_low | rca_ci95_high | router_accuracy | class_accuracy | lint_pass_rate | recovery_under_10s | halluc_evidence_rate | halluc_command_rate | agent_error_rate | abstain_rate | incomplete_rate | applied_rate | fallback_revert_rate | conf_when_correct | conf_when_wrong |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| zero_shot | 14.2% | 44.4% | 26.7% | 26.7% | 26.7% | 0.0% | 0.0% | 0.0% | 73.3% | 0.0% | 73.3% | 26.7% | 83.3% | 0.84 | – |
| text_rag | 27.4% | 60.8% | 43.3% | 43.3% | 43.3% | 3.3% | 0.0% | 0.0% | 50.0% | 6.7% | 56.7% | 43.3% | 80.0% | 0.83 | – |
| graph_rag | 16.7% | 47.9% | 30.0% | 30.0% | 30.0% | 0.0% | 0.0% | 0.0% | 70.0% | 0.0% | 70.0% | 30.0% | 86.7% | 0.86 | – |
| rule_based | 88.6% | 100.0% | 100.0% | 100.0% | 100.0% | 96.7% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 100.0% | 0.0% | – | – |

![Waktu diagnosis](boxplot_diagnosis_time.png)

![Waktu pemulihan](boxplot_recovery_time.png)
