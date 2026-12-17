# SHP2 N-SH2 Domain Mutation Predictions: ThermoMPNN and ESM

Prediction results from ThermoMPNN and ESM for mutations in the N-SH2 domain
of SHP2 (gene: *PTPN11*).

## Overview

This repository contains per-mutation predictions for the N-SH2 domain
(residues [start]–[end]) of SHP2.

- **ThermoMPNN**: structure-based prediction of mutational effects on protein
  stability (ΔΔG, kcal/mol).
- **ESM** ([ESM-1v / ESM2, specify model]): sequence-based, zero-shot scoring of
  mutations using a protein language model.

## Input

- Structure: [PDB ID, chain, resolution]
- Sequence: [UniProt ID, e.g. Q06124]
- Mutations scored: [all single substitutions at every N-SH2 position / a specific list]

## Repository Contents

| File | Description |
|------|-------------|
| `thermompnn_results.csv` | ThermoMPNN ΔΔG predictions per mutation |
| `esm_results.csv` | ESM scores per mutation |
| `[combined_results.csv]` | Merged predictions from both models |
| `[scripts/]` | Code used to generate predictions |

## Column Descriptions

| Column | Description |
|--------|-------------|
| `position` | Residue number (numbering based on [PDB/UniProt]) |
| `wildtype` | Original amino acid |
| `mutant` | Substituted amino acid |
| `ddG` | ThermoMPNN predicted change in stability (kcal/mol) |
| `esm_score` | ESM log-likelihood ratio (mutant vs. wildtype) |

## Interpreting Scores

- **ThermoMPNN ΔΔG**: [state your sign convention, e.g. negative = stabilizing,
  positive = destabilizing. Verify against the version you ran.]
- **ESM score**: higher (less negative) scores suggest the mutation is more
  tolerated by the language model; lower scores suggest it is more disruptive.

## Usage

[Brief steps or commands to reproduce, e.g.]

    python run_thermompnn.py --pdb [file] --chain A --out thermompnn_results.csv
    python run_esm.py --fasta [file] --out esm_results.csv

## Limitations

- Both models are predictors, not experimental measurements.
- ThermoMPNN reflects stability only, not binding or function.
- Scores are not directly comparable across the two models, so compare rankings
  or correlations rather than raw values.

## References

- Dieckhaus et al., ThermoMPNN
- Meier et al. (ESM-1v) / Lin et al. (ESM2)
- [SHP2 structure source]
