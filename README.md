# Phloem metabolites and soybean seed composition

## Objective

Explore associations between phloem metabolites at two stages of seed filling (R5 and R6) and final seed protein and oil content across six soybean genotypes. This is an exploratory, hypothesis-generating analysis, not a predictive model.

## Context

Seed composition in soybean is strongly influenced by carbon and nitrogen supply during grain filling. The question is whether phloem metabolite profiles at R5 and R6 show associations with the final composition of mature seeds in contrasting genotypes.

## Data

- Phloem metabolomics (GC-MS): 6 genotypes × 2 stages (R5, R6) × 3 replicates.
- Seed composition (mature grains): protein and oil content, measured once per genotype.
- Metabolite features are anonymized (`met_01`, `met_02`, ...) with the structure preserved for analysis.
- Preprocessing (KNN imputation, square-root transformation, autoscaling) was done in MetaboAnalyst. The scripts start from the processed tables in `data/processed/`.

## Analysis

1. **Pearson correlations** between each metabolite and each seed composition variable, computed separately for R5 and R6, with heatmaps. Cells are marked when |r| > 0.5 and p < 0.05.
2. **Top associations:** for each composition variable, the five metabolites with the strongest significant correlations (p < 0.05), exported as tables.
3. **ROC analysis:** for each metabolite, the AUC (with confidence interval) for separating high-protein (HP) from low-protein genotypes, ranked by AUC. The ROC curve of the top metabolite is plotted for each stage.

## Results

- Several metabolites show significant correlations with seed protein and oil content at R5 and R6 (see `outputs/tables/` and `outputs/figures/`).
- Protein content and protein concentration are partly independent traits, with different metabolite associations. *[Confirm against the composition variables in the heatmaps.]*
- Met_12 (R5) and Met_01 (R6) had the highest AUC for separating high- and low-protein genotypes.

## Limitations

- **Very small design.** There are six genotypes, and seed composition is a per-genotype value. *[State the unit of analysis here: if correlations use all replicate rows, each genotype's composition value is repeated across its replicates, so the observations are not independent and the correlations and p-values are optimistic. If genotype means are used, n = 6 per correlation.]*
- **No multiple-testing correction.** Many metabolites are tested against each trait, so some significant correlations are expected by chance.
- **ROC without validation.** Metabolites are ranked by AUC on the same data and the best one is reported. With so few genotypes, a high AUC can occur by chance, and the top value is optimistic. A confidence interval narrower than the design justifies should not be read as precision.
- **No predictive claim.** The analysis shows associations in six genotypes. It does not show that early phloem profiles predict final seed composition in new genotypes, which would need independent genotypes or a validation set.
- **Preprocessing outside R.** The MetaboAnalyst step is not reproducible from this repository.

## Possible follow-up

Candidate metabolites could be checked in a larger set of genotypes, with the unit of analysis defined at the genotype level and with correction for multiple testing.

## Tools

R · tidyverse · pheatmap · RColorBrewer · pROC · Quarto · MetaboAnalyst

## Status

Complete as an exploratory analysis. Data pending publication.
