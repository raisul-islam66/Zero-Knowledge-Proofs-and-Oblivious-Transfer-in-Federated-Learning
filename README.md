# Verifiable and Privacy-Preserving Federated Learning for ECG Arrhythmia Classification

*Integrating Zero-Knowledge Proofs and Oblivious Transfer into Federated Averaging*

## Overview

This project implements a Federated Learning prototype for five-class ECG arrhythmia classification on the MIT-BIH dataset. It extends Federated Averaging (FedAvg) with two cryptographic mechanisms:

- **Zero-Knowledge Proofs (ZKP):** verify that each client update lies within a permitted bound without revealing its values.
- **Oblivious Transfer (OT):** let a client retrieve stratum-specific class weights without revealing its selection.

## System Architecture

| Component | Description |
|---|---|
| Model | 1D CNN pretrained on a 10% public split, then frozen |
| Federated parameters | Final classification layer (85 parameters) |
| Clients | 5 simulated, non-IID (Dirichlet, α = 0.5) |
| Training | 5 rounds, 2 local epochs per round |

## Protocol Design

### 1. Zero-Knowledge Range Proof
Each client quantizes its update, forms a Pedersen commitment to every value, and proves that the value lies in [-512, 511] using a non-interactive bit-decomposition proof (Fiat-Shamir transform). The server rejects any update whose proof fails.

### 2. Secure Aggregation
Accepted clients mask their weighted values with pairwise masks that cancel on summation. The server learns only the aggregate and verifies it against the commitments.

### 3. 1-out-of-5 Oblivious Transfer
A Chou-Orlandi style protocol delivers one of five class-weight vectors. The sender does not learn the choice, and the receiver cannot decrypt the other four.

### 4. Threat Simulation
One client submits a poisoned, out-of-range update in every round.

## Working Procedure

### Step 1: Data Preparation
The MIT-BIH training and test files are loaded; each row holds 187 signal samples and a class label. The training data is shuffled, with 10% reserved as a public server set and 90% used by the clients. The test set is used only for evaluation.

### Step 2: Feature Extractor Pretraining
The server trains a 1D CNN on the public set for 8 epochs, using class weights to counter imbalance. The network is then frozen and converts every heartbeat into 16 features.

### Step 3: Client Partitioning
Each class is divided among the 5 clients using Dirichlet proportions, so that clients hold different class mixtures, as separate hospitals might.

### Step 4: Local Training
In each round, every client starts from the current global layer, trains it for 2 epochs on its own features, and computes the update (new weights minus global weights).

### Step 5: Oblivious Transfer
In the ZKP + OT setting, this takes place before local training:

1. The server prepares five class-weight vectors and sends a public value.
2. The client returns a blinded value that encodes its choice.
3. The server encrypts all five vectors and sends them.
4. The client can decrypt only the vector it chose.

### Step 6: Quantization and Proof Generation
The update is multiplied by 100 and rounded to integers. Honest clients clip values to [-512, 511]. The client commits to each value and proves that every bit of the shifted value is 0 or 1, which establishes the range.

### Step 7: Verification
The server checks each proof, which is bound to the method, round and client to prevent replay. An update with an invalid proof is rejected.

### Step 8: Secure Aggregation
Each accepted client weights its update by its sample count and adds pairwise masks. The masks cancel in the sum. The server checks the sum against the commitments and updates the global layer with the weighted average.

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

- The discrete logarithm and computational Diffie-Hellman problems are hard on secp256k1.
- SHA-256 behaves as a random oracle.
- Parties are semi-honest during Oblivious Transfer.
- Clients do not collude with the server or drop out after proof verification.

## Limitations

- Poisoning that remains within the bound is not detected.
- Client keys are not authenticated.
- The implementation is educational and not constant-time.

## Experimental Results

Final-round performance, as recorded in `results/metrics.csv`:

| Metric | FedAvg (no attack) | FedAvg (attack) | FedAvg + ZKP | FedAvg + ZKP + OT |
|---|---|---|---|---|
| Accuracy | | | | |
| Precision (macro) | | | | |
| Recall (macro) | | | | |
| F1-score (macro) | | | | |
| Precision (weighted) | | | | |
| Recall (weighted) | | | | |
| F1-score (weighted) | | | | |
| Proof generation (s/client) | N/A | N/A | | |
| Proof verification (s/client) | N/A | N/A | | |
| Proof size (KB) | N/A | N/A | | |
| OT latency (ms) | N/A | N/A | N/A | |
| OT transfer (bytes) | N/A | N/A | N/A | |
| Malicious update rejection rate | N/A | 0 | | |

### Performance Curves

![Accuracy per round](results/accuracy.png)

![Macro F1-score per round](results/f1_macro.png)

## Reproduction

1. Create a notebook on Kaggle.
2. Attach the **ECG Heartbeat Categorization Dataset** (shayanfazeli).
3. Run all cells in order.
4. Download `results_files.zip` from the Output panel.

## Author

**Sheikh Raisul Islam**
Postgraduate Student, Institute of Information and Communication Technology (IICT), KUET
