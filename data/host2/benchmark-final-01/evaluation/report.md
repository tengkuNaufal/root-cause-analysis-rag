# Hasil evaluasi: results.jsonl

Kebijakan attempt: **reject**; 600 cell dari 600 baris, 0 attempt tidak disertakan. Audit pemilihan dan hash sumber: `selection.json`.

> Sebagian respons live lama tidak memiliki model_evidence_ids; pemeriksaan sitasi untuk respons itu hanya memakai manifest, bukan bukti input model.

Halusinasi di sini adalah proxy ID evidence dan topologi perintah; kebenaran faktual penjelasan tetap dinilai melalui rubrik dengan isi evidence.

Diagnosis yang didukung tetap dinilai ketika proposal ditolak API. command_approval_rate menghitung perintah diekspor yang lolos linter client, bukan bukti pemulihan. proposal_rejection_rate dipisahkan menurut lint/guard. Kandidat yang ditahan API tidak tersedia untuk audit halusinasi perintah dari JSONL saja; hash kandidat bukan isi kandidat.

## Proposal dan validasi perintah

| variant | command_approval_rate | proposal_rejection_rate | proposal_lint_rejection_rate | proposal_guard_rejection_rate |
|---|---:|---:|---:|---:|
| zero_shot | 94.0% | 3.3% | 3.3% | 0.0% |
| text_rag | 98.7% | 1.3% | 1.3% | 0.0% |
| graph_rag | 99.3% | 0.0% | 0.0% | 0.0% |
| rule_based | 100.0% | 0.0% | 0.0% | 0.0% |

## Ringkasan per varian

| Varian | Run | Akurasi akar masalah | Ketepatan perintah | Keberhasilan perbaikan | Diagnosis median (s) | Diagnosis p90 (s) | Pemulihan median (s) | Pemulihan p90 (s) | Halusinasi |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| zero_shot | 150 | 97.3% | 94.0% | 100.0% | 9.12 | 9.53 | 11.41 | 15.95 | 0.0% |
| text_rag | 150 | 100.0% | 98.7% | 100.0% | 9.45 | 10.50 | 12.40 | 16.04 | 0.0% |
| graph_rag | 150 | 99.3% | 99.3% | 100.0% | 10.40 | 10.59 | 12.43 | 16.95 | 0.0% |
| rule_based | 150 | 100.0% | 100.0% | 100.0% | 0.26 | 0.28 | 3.14 | 6.75 | 0.0% |

Akurasi = router dan kelas akar masalah cocok dengan ground truth. Ketepatan perintah = lolos linter dan jaringan pulih oleh perintah agen. Keberhasilan perbaikan = pulih oleh perintah agen di antara run yang perintahnya dijalankan (– bila belum ada eksekusi). Pemulihan lewat fallback revert katalog tidak dihitung. Waktu diagnosis = t_diagnosis_done − t_symptom; waktu pemulihan = t_verified − t_symptom, hanya untuk run yang dipulihkan agen.

## Akurasi per kelas fault

| gt_class | zero_shot | text_rag | graph_rag | rule_based |
|---|---:|---:|---:|---:|
| bgp_inbound_filter | 100.0% | 100.0% | 100.0% | 100.0% |
| bgp_missing_network | 100.0% | 100.0% | 100.0% | 100.0% |
| bgp_neighbor_shutdown | 100.0% | 100.0% | 100.0% | 100.0% |
| bgp_wrong_remote_as | 100.0% | 100.0% | 100.0% | 100.0% |
| link_down | 73.3% | 100.0% | 93.3% | 100.0% |
| mtu_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| ospf_area_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| ospf_auth_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| ospf_hello_mismatch | 100.0% | 100.0% | 100.0% | 100.0% |
| wrong_ip_address | 100.0% | 100.0% | 100.0% | 100.0% |

## Detail

| variant | rca_ci95_low | rca_ci95_high | router_accuracy | class_accuracy | lint_pass_rate | recovery_under_10s | halluc_evidence_rate | halluc_command_rate | agent_error_rate | abstain_rate | incomplete_rate | applied_rate | fallback_revert_rate | conf_when_correct | conf_when_wrong |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| zero_shot | 93.3% | 99.0% | 97.3% | 97.3% | 94.0% | 18.0% | 0.0% | 0.0% | 2.7% | 0.0% | 2.7% | 94.0% | 6.0% | 0.99 | – |
| text_rag | 97.5% | 100.0% | 100.0% | 100.0% | 98.7% | 18.7% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 98.7% | 1.3% | 0.99 | – |
| graph_rag | 96.3% | 99.9% | 99.3% | 99.3% | 99.3% | 13.3% | 0.0% | 0.0% | 0.7% | 0.0% | 0.7% | 99.3% | 0.7% | 0.98 | – |
| rule_based | 97.5% | 100.0% | 100.0% | 100.0% | 100.0% | 96.7% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 100.0% | 0.0% | – | – |

![Waktu diagnosis](boxplot_diagnosis_time.png)

![Waktu pemulihan](boxplot_recovery_time.png)
