# SHP2 N-SH2 Domain Mutation Predictions: ThermoMPNN and ESM

Prediction results from ThermoMPNN, ESM, and Rosetta for mutations in the N-SH2 domain
of SHP2 (gene: *PTPN11*).

## Overview

This repository contains per-mutation predictions for the N-SH2 domain
(residues [0]–[103]) of SHP2.

- **ThermoMPNN**: structure-based prediction of mutational effects on protein
  stability (ΔΔG, kcal/mol).
- **ESM** ([ESM-1v / ESM2, specify model]): sequence-based, zero-shot scoring of
  mutations using a protein language model.
- **Rosetta**: (

## Input

- Structure: [PDB ID, chain, resolution]
- Sequence: [UniProt ID, e.g. Q06124]

## Repository Contents

| File | Description |
|------|-------------|
| `Full Predictions + Filtered.csv` | Merged predictions from all models on a select few mutations|

## Column Descriptions

| Column | Description |
|--------|-------------|
| `ThermoMPNN` | ThermoMPNN stability prediction |
| `Rosetta` | Rosetta stability prediction |
| `ESM` | ESM stability prediction |
| `mutation` | Substituted amino acid (wildtype, position, amino acid) |

## Interpreting Scores

- **ThermoMPNN ΔΔG**: [positive = destabilizing]
- **ESM score**: less negative scores suggest the mutation is more
  tolerated; lower scores suggest it is more disruptive.
- **Rosetta score**: Identical to ThermoMPNN

## Usage

    python run_thermompnn.py --pdb [file] --chain A --out thermompnn_results.csv
    python run_esm.py --fasta [file] --out esm_results.csv

## Limitations

- Both models are predictors, not experimental measurements.
- ThermoMPNN reflects stability only, not binding or function.
- Scores are not directly comparable across the two models, so compare rankings
  or correlations rather than raw values.

## References

- Dieckhaus et al. (ThermoMPNN)
- Meier et al. (ESM-1v) / Lin et al. (ESM2)
- Degn et al. (Rosetta)
- [SHP2 structure source]
