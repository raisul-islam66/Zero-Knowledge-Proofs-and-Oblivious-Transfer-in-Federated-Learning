# Secure Federated Learning for ECG Arrhythmia Classification Using ZKP and OT

*Verifiable client updates and private class-weight selection in FedAvg*

## Overview

This project implements a Federated Learning prototype for five-class ECG arrhythmia classification on the MIT-BIH dataset. It extends Federated Averaging (FedAvg) with two cryptographic mechanisms:

- **Zero-Knowledge Proofs (ZKP):** check that each client update satisfies an approximate norm bound without revealing its values.
- **Oblivious Transfer (OT):** let a client retrieve a class-weight profile without revealing its selection.

## System Architecture

| Component | Description |
|---|---|
| Model | MLP (32-16-5) on average-pooled heartbeats |
| Federated parameters | All 613 parameters |
| Clients | 5 simulated, non-IID (Dirichlet, α = 0.5) |
| Training | 15 rounds, 2 local epochs per round |

## Protocol Design

### 1. Zero-Knowledge Norm-Bound Proof
Each client quantizes its update and forms a Pedersen commitment to every value. The Fiat-Shamir transform then selects 20 random ±1 projections of the update, and the client proves by bit decomposition that each lies in [-32768, 32767]. The server rejects any update whose proof fails.

### 2. Secure Aggregation
Accepted clients mask their weighted values with pairwise masks that cancel on summation. The server learns only the aggregate and verifies it against the commitments.

### 3. 1-out-of-5 Oblivious Transfer
A Chou-Orlandi style protocol delivers one of five class-weight vectors. The sender does not learn the choice, and the receiver cannot decrypt the other four.

### 4. Threat Simulation
One client submits a sign-flipped update scaled by 20 in every round. In the ZKP settings it also alternates with tampered and replayed proofs.

## Working Procedure

### Step 1: Data Preparation
The MIT-BIH training and test files are loaded; each row holds 187 signal samples and a class label. Up to 20,000 training beats are used. Each beat is z-scored and average-pooled to 32 features. The test set is used only for evaluation.

### Step 2: Model Initialization
The server initializes the MLP with random weights. The model is kept small so that every parameter can be committed and proven.

### Step 3: Client Partitioning
Each class is divided among the 5 clients using Dirichlet proportions, so that clients hold different class mixtures, as separate hospitals might. Each client keeps 10% of its data for local validation.

### Step 4: Local Training
In each round, every client starts from the current global model, trains it for 2 epochs, and computes the update (new weights minus global weights).

### Step 5: Oblivious Transfer
In the ZKP + OT setting, this takes place before local training:

1. The server prepares five class-weight vectors and sends a public value.
2. The client returns a blinded value that encodes its choice (its dominant class).
3. The server encrypts all five vectors and sends them.
4. The client can decrypt only the vector it chose.

### Step 6: Quantization and Proof Generation
Honest clients clip the L2 norm of the update to 4. The update is multiplied by 2048 and rounded to integers. The client commits to each value and generates the projection proofs.

### Step 7: Verification
The server checks each proof, which is bound to the method, round, client and sample count to prevent replay. An update with an invalid proof is rejected.

### Step 8: Secure Aggregation
Each accepted client weights its update by its sample count and adds pairwise masks. The masks cancel in the sum. The server checks the sum against the commitments and updates the global model with the weighted average.

### Step 9: Evaluation
The global model is tested after every round. Accuracy, precision, recall and F1-score are recorded, together with proof time, OT overhead and rejection rate.

### Experimental Settings

| Setting | Attack | ZKP and masking | OT |
|---|---|---|---|
| FedAvg (baseline) | No | No | No |
| FedAvg (under attack) | Yes | No | No |
| FedAvg + ZKP | Yes | Yes | No |
| FedAvg + ZKP + OT | Yes | Yes | Yes |

The OT setting also changes the class weights, so its accuracy difference from FedAvg + ZKP reflects that change, not the transfer itself.

## Security Assumptions

- The discrete logarithm and computational Diffie-Hellman problems are hard in a 256-bit prime-order subgroup of a 2048-bit prime field.
- SHAKE-256 behaves as a random oracle.
- Parties are semi-honest during Oblivious Transfer.
- Clients do not collude with the server or drop out after proof verification.

## Limitations

- The norm bound is approximate: updates with norm between about 4 and 16 may pass.
- Poisoning that remains within the bound is not detected.
- Client keys and sample counts are not authenticated.
- The implementation is educational and not constant-time.

## Experimental Results

Final-round performance, as recorded in `results/metrics.csv`:

| Metric | FedAvg (no attack) | FedAvg (attack) | FedAvg + ZKP | FedAvg + ZKP + OT |
|---|---|---|---|---|
| Accuracy | 0.9451 | 0.8530 | 0.9456 | 0.9397 |
| Precision (macro) | 0.7476 | 0.5997 | 0.7458 | 0.7145 |
| Recall (macro) | 0.6000 | 0.2724 | 0.6052 | 0.6048 |
| F1-score (macro) | 0.6490 | 0.3028 | 0.6534 | 0.6383 |
| Precision (weighted) | 0.9375 | 0.8376 | 0.9378 | 0.9311 |
| Recall (weighted) | 0.9451 | 0.8530 | 0.9456 | 0.9397 |
| F1-score (weighted) | 0.9373 | 0.8035 | 0.9381 | 0.9324 |
| Proof generation (s/client) | N/A | N/A | 2.178 | 2.179 |
| Proof verification (s/client) | N/A | N/A | 4.889 | 4.887 |
| Proof size (KB) | N/A | N/A | 418.2 | 418.2 |
| Secure aggregation (s/round) | N/A | N/A | 1.166 | 1.163 |
| OT latency (ms) | N/A | N/A | N/A | 27.37 |
| OT transfer (bytes) | N/A | N/A | N/A | 872 |
| Malicious update rejection rate | N/A | 0 | 1.0 | 1.0 |
| False rejection rate | N/A | N/A | 0.0 | 0.0 |

### Analysis

- **Effect of the attack:** one poisoned client reduces accuracy from 0.9451 to 0.8530 and macro F1-score from 0.6490 to 0.3028.
- **Effect of ZKP:** every malicious update was rejected and no honest update was. Performance matches the no-attack baseline (accuracy 0.9456, macro F1 0.6534). The excluded client holds only 630 of the 20,000 training beats.
- **Effect of OT-based class weights:** accuracy (0.9397) and macro F1-score (0.6383) are slightly lower than with ZKP alone, so the chosen weight profiles did not improve classification in this run.
- **Class imbalance:** macro F1-score is far below accuracy, which shows that the minority classes are harder to detect than normal beats.
- **Overhead:** proofs are the main cost, at about 7.1 s of generation and verification per client per round. OT takes about 27 ms.

These results come from a single run (seed 42), so small differences should not be treated as significant.

### Performance Curves

![Accuracy per round](results/accuracy_curve.png)

![Macro F1-score per round](results/f1_curve.png)

### Confusion Matrices

![Confusion matrices](results/confusion_matrices.png)

## Reproduction

1. Create a notebook on Kaggle.
2. Attach the **ECG Heartbeat Categorization Dataset** (shayanfazeli).
3. Run all cells in order.

## Author

**Sheikh Raisul Islam**  
Postgraduate Student, Institute of Information and Communication Technology (IICT), KUET
