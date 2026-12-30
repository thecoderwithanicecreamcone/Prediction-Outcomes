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

$$
\Delta\Delta G = \Delta G_{\mathrm{mutant}}-\Delta G_{\mathrm{WT}}
$$

Where:

- ΔG_mutant represents the mutant's predicted folding stability free energy.
- ΔG_WT represents the corresponding wild-type value.

Under the conventional convention used for ThermoMPNN:

- Positive ΔΔG: Destabilizing.
- Negative ΔΔG: Stabilizing.

**2. ESM-1v**

ESM-1v uses masked marginal scoring to evaluate the compatibility of an amino acid substitution with learned protein sequence patterns.

The mutation score is calculated as:

$$
S_{\mathrm{ESM}} =
\log P(a_{\mathrm{mut}}\mid x_{\mathrm{masked}})
$$
-
$$
\log P(a_{\mathrm{WT}}\mid x_{\mathrm{masked}})
$$

Where:

- a_mut represents the substituted amino acid.
- a_WT represents the original amino acid.
- x_masked represents the protein sequence with the mutation position masked.

Interpretation:

- Positive score: The mutant amino acid is more favored by ESM-1v.
- Negative score: The mutant amino acid is less favored by ESM-1v.
- Near-zero score: Similar sequence compatibility.

**Important:** ESM-1v scores represent sequence compatibility, not direct thermodynamic stability changes. They should not be reported as ΔΔG or interpreted as experimentally measured stability values.

**3. Rosetta**

Rosetta evaluates protein structures using molecular energy functions. In this project, the `ref2015_cart` score function is used.

The energy difference is calculated as:

$$
\Delta E_{\mathrm{Rosetta}} =
E_{\mathrm{mutant}}-E_{\mathrm{WT}}
$$

The implementation uses local structural optimization and selects the lowest-energy result from three repetitions for each variant.

Interpretation:

- Positive energy difference: Higher mutant energy, consistent with destabilization.
- Negative energy difference: Lower mutant energy, consistent with stabilization.

Rosetta energies are reported in Rosetta Energy Units (REU), not automatically in kcal/mol. These values should not be directly compared numerically with thermodynamic ΔΔG predictions.

**4. FoldX**

FoldX estimates changes in protein folding stability using an empirical energy function.

The conventional stability difference is expressed as:

$$
\Delta\Delta G_{\mathrm{FoldX}} =
\Delta G_{\mathrm{mutant}}-\Delta G_{\mathrm{WT}}
$$

The workflow uses `RepairPDB` followed by `BuildModel`, with three model runs.

Interpretation:

- Positive ΔΔG: Destabilizing.
- Negative ΔΔG: Stabilizing.

FoldX stability predictions are generally reported in kcal/mol.

## Sign Convention Summary

| Method | Positive Score | Negative Score |
|---|---|---|
| ThermoMPNN | Destabilizing | Stabilizing |
| ESM-1v | More sequence-compatible | Less sequence-compatible |
| Rosetta | Higher mutant energy | Lower mutant energy |
| FoldX | Destabilizing | Stabilizing |

The scoring conventions above refer to the calculations implemented in this project. Model outputs must be checked against their original documentation and output definitions before interpretation.

## Repository Contents

| File | Description |
|---|---|
| `Full Predictions + Filtered` | Combined prediction dataset containing results from the computational models for selected mutations. |
| `Stability_Predictor.ipynb` | Computational notebook used to generate and process stability predictions, where included. |

Additional scripts, input structures, and intermediate datasets may be included as the project develops.

## Column Descriptions

| Column | Description |
|---|---|
| `mutation` | Amino acid substitution, represented using the original residue, position, and substituted residue. |
| `ThermoMPNN` | ThermoMPNN-predicted stability change. |
| `ESM` | ESM-1v masked marginal mutation score. |
| `Rosetta` | Rosetta-derived mutant–wild-type energy difference. |
| `FoldX` | FoldX-predicted folding stability change. |

Additional columns may contain normalized, percentile-based, or processed prediction values.

## Methodology

The computational workflow consists of:

1. **Structure and sequence preparation:** Obtain the SHP2 N-SH2 domain sequence and structural representation.
2. **Mutation selection:** Identify amino acid substitutions for computational evaluation.
3. **Prediction generation:** Evaluate selected mutations using ThermoMPNN, ESM-1v, Rosetta, and FoldX.
4. **Data processing:** Collect model outputs and organize predictions into a combined dataset.
5. **Comparative analysis:** Examine agreement, disagreement, and differences in prediction magnitude across methods.
6. **Experimental comparison:** Compare computational predictions against experimentally measured changes in protein stability.

## Experimental Validation

An important objective of this research is to evaluate computational predictions against experimental measurements.

The experimental component focuses on expressing mutant SHP2 N-SH2 proteins and evaluating their thermal stability using Differential Scanning Fluorimetry (DSF).

DSF measures protein melting temperature (Tm), which can be used to compare the thermal stability of mutant proteins against the wild-type protein.

The experimental difference in melting temperature is calculated as:

$$
\Delta T_m =
T_{m,\mathrm{mutant}}-T_{m,\mathrm{WT}}
$$

Interpretation:

- Negative ΔTm: Lower mutant melting temperature.
- Positive ΔTm: Higher mutant melting temperature.
- Near-zero ΔTm: Little difference in melting temperature.

**Important:** ΔTm and ΔΔG are different physical quantities. A change in melting temperature does not directly equal a change in Gibbs free energy. Experimental measurements must therefore be interpreted appropriately when evaluating computational predictions.

## Evaluation Metrics

When sufficient experimental measurements are available, the following metrics may be used:

| Metric | Purpose |
|---|---|
| Pearson correlation (r) | Measures linear association between predictions and experimental measurements. |
| Spearman correlation (ρ) | Measures agreement in relative rankings. |
| Root Mean Squared Error (RMSE) | Measures the magnitude of prediction errors when predictions and experimental values share compatible units. |
| Mean Absolute Error (MAE) | Measures average absolute prediction error when values are on compatible scales. |

ESM-1v sequence compatibility scores should be evaluated separately from thermodynamic stability predictions unless an appropriate calibration method is established.

## Limitations

- Computational predictions are estimates and do not replace experimental measurements.
- ThermoMPNN predictions depend on the structural representation and model assumptions.
- ESM-1v sequence compatibility scores do not directly measure thermodynamic stability.
- Rosetta predictions depend on the structural model, energy function, and modeling protocol.
- FoldX predictions depend on structure preparation and its empirical energy function.
- Prediction scores from different models are not necessarily comparable on the same numerical scale.
- Structural inaccuracies, residue numbering, and mutation selection can influence prediction quality.
- Thermal stability measurements do not necessarily capture every aspect of protein stability or biological function.
- Agreement between computational models does not independently establish experimental accuracy.

## References

- **ThermoMPNN:** Dieckhaus et al. — ThermoMPNN publication.
- **ESM-1v:** Meier et al. (2021) — *Language models enable zero-shot prediction of the effects of mutations on protein function.*
- **ESM-2:** Lin et al. (2023) — *Evolutionary-scale prediction of atomic-level protein structure with a language model.*
- **Rosetta:** Cite the specific Rosetta method, scoring function, and protocol used in this project.
- **FoldX:** Cite the FoldX methodology and relevant software publication.
- **Protein Structure:** RCSB Protein Data Bank, PDB ID: `9Z70`.

---

**Disclaimer:** All computational predictions presented in this repository are model-derived estimates. Their accuracy must be independently evaluated against appropriate experimental measurements.
