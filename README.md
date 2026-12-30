# SHP2 N-SH2 Domain: Computational Mutation Stability Predictions

Comparative computational analysis of amino acid substitutions in the N-SH2 domain of SHP2 (*PTPN11*) using ThermoMPNN, ESM-1v, Rosetta, and FoldX.

## Research Objective

This project investigates how accurately different computational methods predict the effects of amino acid substitutions on the stability of the N-SH2 domain of SHP2.

Predictions from four computational approaches are generated, processed, and compared to examine differences in their assessments of individual mutations. An important objective is to identify mutations for which computational methods disagree and investigate whether these disagreements correspond to differences observed through experimental measurements.

Ultimately, this research aims to evaluate the reliability of computational protein stability predictors and identify conditions under which their predictions may be inaccurate.

## Overview

The repository contains per-mutation prediction results for the N-SH2 domain of SHP2, covering residues 0–103 in the current dataset.

Four computational methods are used:

- **ThermoMPNN:** A structure-based deep learning model that predicts changes in protein stability resulting from amino acid substitutions.
- **ESM-1v:** A protein language model that evaluates amino acid substitutions using masked marginal probabilities derived from learned protein sequence representations.
- **Rosetta:** A computational protein modeling framework used to evaluate structural and energetic effects of mutations.
- **FoldX:** An empirical force-field-based computational method used to estimate changes in protein folding stability.

Each method provides a different computational approach to evaluating the effects of amino acid substitutions.

## Computational Models and Scoring Methods

| Model | Approach | Output |
|---|---|---|
| ThermoMPNN | Structure-based deep learning | Predicted stability change (ΔΔG) |
| ESM-1v | Protein language model | Masked marginal mutation score |
| Rosetta | Structure-based molecular modeling | Mutant–wild-type energy difference |
| FoldX | Empirical force field | Predicted folding stability change (ΔΔG) |

### Scoring Equations

The four methods do not calculate identical quantities. Their outputs must therefore be interpreted according to their respective scoring conventions.

**1. ThermoMPNN**

ThermoMPNN predicts the change in protein stability associated with a mutation.

The conventional stability difference is expressed as:

\[
\Delta\Delta G = \Delta G_{\mathrm{mutant}}-\Delta G_{\mathrm{WT}}
\]

Where:

- ΔG_mutant represents the mutant's predicted folding stability free energy.
- ΔG_WT represents the corresponding wild
