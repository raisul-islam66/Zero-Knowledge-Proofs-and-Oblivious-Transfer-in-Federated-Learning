Dataset: mitbih, clients: 5, rounds: 15, Non-IID alpha=0.5, seed: 42

| Metric | Plain FedAvg (no attack) | Plain FedAvg | FedAvg + ZKP | FedAvg + ZKP + OT |
|---|---|---|---|---|
| accuracy | 0.9451 | 0.853 | 0.9456 | 0.9397 |
| precision_macro | 0.7476 | 0.5997 | 0.7458 | 0.7145 |
| precision_weighted | 0.9375 | 0.8376 | 0.9378 | 0.9311 |
| recall_macro | 0.6 | 0.2724 | 0.6052 | 0.6048 |
| recall_weighted | 0.9451 | 0.853 | 0.9456 | 0.9397 |
| f1_macro | 0.649 | 0.3028 | 0.6534 | 0.6383 |
| f1_weighted | 0.9373 | 0.8035 | 0.9381 | 0.9324 |
| local_val_acc | 0.941 | 0.9356 | 0.95 | 0.9418 |
| prove_s_per_client | - | - | 2.178 | 2.179 |
| verify_s_per_client | - | - | 4.889 | 4.887 |
| proof_KB | - | - | 418.2 | 418.2 |
| secagg_s_per_round | - | - | 1.166 | 1.163 |
| ot_ms | - | - | - | 27.37 |
| ot_bytes | - | - | - | 872 |
| attack_rejection_rate | - | 0.0 | 1.0 | 1.0 |
| false_rejection_rate | - | - | 0.0 | 0.0 |
