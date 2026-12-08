# CYP Phenoconversion and Antidepressant Switching in All of Us

This repository contains R analysis scripts for a pharmacogenomics study investigating the effect of CYP enzyme phenoconversion on antidepressant switching behaviour, using data from the NIH *All of Us* Research Program (Controlled Tier Dataset v8).

Phenoconversion occurs when concomitant medications inhibit or induce CYP enzymes (CYP2D6, CYP2C19), shifting a patient's predicted drug-metaboliser phenotype away from what their genotype alone would indicate. This study examines whether phenoconversion-adjusted metaboliser status is associated with antidepressant switching.

## Data Source

All data are extracted from the *All of Us* Research Workbench via BigQuery. Scripts are designed to run in the AoU Researcher Workbench (Jupyter with R kernel). No individual-level data are stored in this repository.

## Scripts

All scripts are R Jupyter notebooks located in `scripts/`. They should be run in the order listed below, as later scripts depend on outputs from earlier ones.

### 1. Data Extraction and Preparation

| Script | Description |
|--------|-------------|
| `Extract_Phenotypes.ipynb` | Extracts participant phenotype data from AoU BigQuery: demographics (sex at birth, date of birth), BMI, survey responses (smoking, alcohol, income, education, stress), condition occurrences (MDD, anxiety, bipolar disorder, psychotic disorders, insomnia, migraine), and CIDI-SF depression screening with DSM MDD criteria scoring. Outputs `Phenotypes.csv`. |
| `Prescription_Cleaning.ipynb` | Extracts antidepressant prescriptions from the AoU `drug_exposure` table. Identifies specific antidepressants by drug name matching, classifies them into mechanism-based categories (SSRI, SNRI, TCA, NDRI, NaSSA, SARI, MAOI, Serotonin Modulator, NRI, NMDA Antagonist, Serotonin Precursor), estimates prescription end dates from `days_supply`, and imputes missing durations as 30 days (the median for antidepressants). Outputs `PrescriptionData_ADonly.csv`. |
| `Prescription_Episodes.ipynb` | Groups individual dispensing records into continuous prescription episodes using a 90-day maximum clearing window gap threshold. Uses a `data.table` cumulative-sum approach to efficiently merge overlapping or closely spaced records for the same drug into episodes. Outputs `AD_processed_v2.csv`. |

### 2. Treatment Outcomes and CYP Modulator Identification

| Script | Description |
|--------|-------------|
| `CYP_Treatment_Phenotypes.ipynb` | Applies study inclusion criteria (at least 2 dispensing records, at least 12 years old at first antidepressant). Identifies monotherapy vs combination therapy episodes (allowing up to 28-day cross-tapers at episode boundaries). Classifies treatment outcomes as Switching, Continuation, or Discontinuation. Defines concomitant CYP exposure windows. Generates outcome files across multiple switching time-window definitions (early/90-day/180-day/late/all). Outputs `Main_CYP_Outcomes_*.csv`. |
| `CYP_Extract_Modulation.ipynb` | Extracts CYP2C19 and CYP2D6 modulator prescriptions from AoU, categorised by inhibition/induction strength (strong/moderate/weak inhibitors; moderate/weak inducers). Separates antidepressant and non-antidepressant modulators. Includes oral contraceptives as CYP2C19 weak inhibitors and negative control drugs (pravastatin, rosuvastatin). Flags baseline (60-day pre-index) and concomitant exposure. Calculates treatment complexity via ATC level-1 class counts. Outputs `Main_CYP_Outcomes_CypModulators_Complexity_*.csv`. |

### 3. Pharmacogenomic Integration and Phenoconversion

| Script | Description |
|--------|-------------|
| `CYP_Phenoconversion.ipynb` | Integrates pharmacogenomic data (CYP2D6 via Cyrius caller, CYP2C19, CYP2B6) with treatment outcomes. Performs extensive quality control: Cyrius PASS filter for CYP2D6, exclusion of indeterminate calls, and CPIC concordance validation for both genes. Implements an activity-score-based phenoconversion algorithm that applies modulation factors to baseline genotype-derived activity scores (strong inhibitor = 0.1, moderate = 0.5, weak = 0.75; moderate inducer = 1.5, weak inducer = 1.25). Inhibitor effects trump inducer effects for CYP2C19. Creates antidepressant-specific modulator indicators. Outputs `Main_CYP_Outcomes_Phenoconversion_*.csv`. |

### 4. Main Analysis

| Script | Description |
|--------|-------------|
| `CYP_Index_Antidepressant_Switching.ipynb` | Main analysis script. Runs drug-specific logistic regression models examining the association between CYP metaboliser phenotype and antidepressant switching. Models include: genotype-derived phenotype (categorical), phenoconversion-adjusted phenotype (categorical), genotype and phenoconverted activity scores (continuous), activity score x modulator interaction terms, and negative control (CYP-inert statin) analyses. Adjusts for age, sex, education, income, ancestry, prior antidepressant use, and treatment complexity. Analyses are stratified by ancestry (all participants and European-only) and CYP exposure window (any follow-up, baseline-only, concomitant-only). Results are FDR-corrected. Outputs results to `All_Results_CYP.xlsx`. |
| `CYP_Descriptive_Analyses.ipynb` | Generates descriptive statistics, summary figures, and Table 1 for the analytic cohort. Includes: CYP2D6/CYP2C19 activity score distributions, genotype-derived phenotype frequencies by ancestry, switching rates by antidepressant, time-to-switch distributions, phenoconversion prevalence summaries, CYP modulator exposure prevalence by drug and by sex, and cohort characteristics stratified by switching status. Outputs figures and summary sheets to `All_Results_CYP.xlsx`. |

### 5. Sensitivity Analyses

| Script | Description |
|--------|-------------|
| `CYP_Phenoconversion_modfactor_sensitivity.ipynb` | Sensitivity analysis varying the phenoconversion modulation factors across four alternative parameterisations: Borges-style (strong = 0, moderate = 0.5, weak = 0.5), Extreme (strong = 0, moderate = 0.25, weak = 0.5), Linear (strong = 0.25, moderate = 0.5, weak = 0.75), and Attenuated (strong = 0.5, moderate = 0.75, weak = 0.9). Generates phenoconversion output files for each parameterisation. |
| `CYP_Index_AD_Switching_modfactor_sensitivity.ipynb` | Runs the full switching regression analysis pipeline (as in `CYP_Index_Antidepressant_Switching.ipynb`) separately for each of the four alternative modulation factor parameterisations generated by the sensitivity script above. Outputs results to `All_Results_CYP.xlsx`. |
| `Last_Exposure_Outcomes.ipynb` | Alternative outcome definition using a 365-day switching window (vs 180-day in the main analysis). Re-derives treatment outcomes from prescription episodes with this extended window to assess robustness of results to the choice of follow-up period. Outputs `Main_CYP_Outcomes_365.csv`. |

## Requirements

All scripts are written in R and use the following key packages:

- `bigrquery` (AoU BigQuery access)
- `tidyverse` / `dplyr` / `tidyr` / `ggplot2`
- `data.table`
- `lubridate`
- `tableone`
- `openxlsx` / `readxl`
- `nnet`, `pROC`
- `paletteer`, `cowplot`, `scales`, `ggalluvial`

## Notes

- All scripts are designed to run on the AoU Researcher Workbench. File paths reference the workspace bucket (`~/workspace/`).
- Results are not included in this repository.
- Small cell counts (< 20) are suppressed in accordance with *All of Us* data use policies.
