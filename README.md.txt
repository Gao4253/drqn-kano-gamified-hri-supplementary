# Supplementary materials

KANO-constrained sequential decision optimization using deep recurrent Q-learning for human–robot interaction

This repository contains the supplementary materials of the above manuscript. All files are in English and free of participant-level records.

## Contents

| File | Content | Related section |
|---|---|---|
| S1_annotation_protocol.pdf | Pairing of SEED-VII recordings with interaction records, operational definitions of the four behavioural categories, annotation and consensus procedure, agreement matrices | 4.1.2 |
| S2_experimental_configurations.pdf | Decision step and episode length, state, action set, encoder, optimiser, discount, buffer, target network, exploration, training budget, baselines, data use, hardware and software | 4.1.1, 4.2.5 |
| S3_per_seed_results.pdf | Per-seed convergence steps, episode reward and completion rate for DRQN, the three baselines and variants V1–V6 | 4.2.3, 4.2.5 |
| S4_sensitivity_analysis.pdf | Sensitivity to reward weights, sequence length, hidden dimension, learning rate, discount factor, buffer capacity and batch size | 4.2.3 |
| S5_drqn_reference_implementation.py | Minimal reference implementation of DRQN training with feasibility masking, masked target and segment-level replay | 3.2.2, 3.2.3 |
| S6_latency_statistics.pdf | Latency distribution over 2,000 inference cycles | 4.2.4 |

## Usage

    pip install torch
    python S5_drqn_reference_implementation.py

The script is a reference implementation only; it runs on randomly generated transitions and contains no experimental data.

## Data protection

No participant-level records, videos, EEG or eye-tracking data are included. S1 reports only pairing rules, label definitions and aggregate agreement statistics.

## License

Code (S5) is released under the MIT License (see LICENSE). Documents and tables (S1–S4, S6) are released under CC BY 4.0.

## Citation

Please cite the article and the Zenodo record listed in the Declarations of the article.