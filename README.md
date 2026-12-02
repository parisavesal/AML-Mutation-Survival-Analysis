# AML Somatic Mutations & Survival Analysis

An educational computational oncology workflow examining somatic mutations and overall survival in the TCGA acute myeloid leukemia (LAML) example bundled with maftools.

## Objectives

- Characterize mutation frequencies, burden and substitution spectra.
- Visualize frequently mutated genes and FLT3 protein alterations.
- Compare survival by FAB classification and FLT3 mutation status.
- Estimate hazard ratios and confidence intervals using Cox regression and inspect proportional-hazards diagnostics.

## Workflow

1. Load bundled MAF and clinical annotations with maftools.
2. Export sample and gene summaries; generate oncoplots and Ti/Tv plots.
3. Validate survival fields, convert event status, and exclude invalid observations.
4. Fit Kaplan–Meier curves and Cox models for FAB and FLT3 groups.
5. Export statistical estimates, log-rank results, and model diagnostics.

## Reproduce the analysis

Requires R, BiocManager, maftools, survival, ggfortify and ggplot2. The script installs missing dependencies and uses the example data provided by maftools.

```bash
Rscript analysis.R
```

Run from the repository root. Generated outputs are written to `Week3_R_outputs/`, including mutation plots, Kaplan–Meier figures, clinical tables, hazard ratios, 95% confidence intervals, and diagnostic summaries. The FLT3 lollipop plot is conditional on annotation availability.

## Scientific limitations

This is an exploratory coursework analysis, not a validated clinical prognostic model. The survival models are unadjusted for potential confounders. Before interpreting FLT3 status, verify which clinical samples have mutation coverage. Confirm the event coding and time definition against the source documentation. Associations do not establish causation.

## Validation status

The original preparation contained placeholders rather than independently verified numerical survival results. Run the R workflow, inspect generated outputs and record package versions before reporting any estimates. No numerical survival claims are made here.

## Skills demonstrated

R · Bioconductor · maftools · survival analysis · Cox regression · Kaplan–Meier estimation · genomic data visualization

Coursework: Computational Biomedicine, University of Göttingen. Verify course and data-sharing permissions before distributing derived material.
