# Association between homologous and heterologous COVID-19 vaccination schedules and severe outcomes after SARS-CoV-2 infection in Andalusia, Spain: a population-based retrospective cohort study

This repository contains the analysis pipeline for a population-based
retrospective cohort study of COVID-19 vaccination schedules (brand, number of
doses, homologous or heterologous combination) and time since the most recent
immunizing event, in relation to severe outcomes after SARS-CoV-2 infection in
Andalusia, Spain. The pipeline builds the analytic dataset from raw
administrative and clinical extracts, describes the study population and fits
generalized additive models (GAMs) for a composite severe outcome
(hospitalization, ICU admission or 30-day mortality after infection).

## Study design

- **Design:** population-based retrospective cohort study.
- **Period:** March 1, 2020 – March 31, 2022.
- **Data source:** Population Health Database of Andalusia (BPS, *Base
  Poblacional de Salud*): population registry, SARS-CoV-2 PCR results,
  COVID-19 vaccination registry, chronic disease registry (PUPA) and hospital
  discharge records (CMBD).
- **Population:** SARS-CoV-2 infection episodes in individuals aged 12 years
  or older with recorded sex. Exclusions: individuals with four or more vaccine
  doses, 12–17-year-olds with three doses, and episodes with conflicting
  vaccine records on the same date. The analytic dataset contains 686,511
  infection episodes in 671,221 individuals.
- **Infection episodes and reinfections:** an episode starts with a positive
  PCR; a new positive PCR at least 90 days after the previous episode is a
  reinfection (15,290 reinfection episodes: 15,120 second and 170 third
  episodes).
- **Exposures:** vaccination regimen at infection (doses received at least 14
  days before infection), by number of doses and brand combination
  (`vac_1shot`, `vac_2shot`, `vac_3shot`), and time since the most recent
  immunizing event (vaccination or previous infection), in bands.
- **Outcome:** composite severe outcome (CSO): COVID-19 hospitalization, ICU
  admission or death within 30 days of infection (51,529 episodes with CSO).

## Analysis

- Three binomial GAMs (`mgcv::gam()`, REML), one per number of doses (one,
  two and three doses). The regimen variable uses unvaccinated individuals as
  the reference; time since the most recent immunization uses "no previous
  immunization" as the reference.
- Covariates: age (penalized regression spline), sex, variant period, time
  since the most recent immunization and twelve chronic conditions (asthma,
  ischemic heart disease, hepatic cirrhosis, diabetes, COPD, chronic liver
  disease, hypertension, heart failure, chronic kidney disease, HIV,
  hematologic cancer and solid organ cancer).
- Results are adjusted odds ratios (ORs) with 95% confidence intervals and
  Wald p-values, shown as forest plots and OR tables. Smooth terms for age and
  for time since the most recent immunization (with change points) are shown
  as figures.
- Estimates are associations among infected individuals; they are not
  estimates of vaccine effectiveness.

## Repository structure

```
analysis/   R Markdown notebooks implementing the analysis pipeline (see below)
Rfiles/     Intermediate and final analytic datasets (.rds; not version-controlled)
data/       Exported odds-ratio (OR) tables in CSV format
figures/    Generated plots and exported tables (PNG), organized by type:
              Forest_plot/  forest plots of GAM-based odds ratios
              GAM_plot/     GAM smooth-term plots (age; days since last
                            immunization with change points)
              OR/           odds-ratio tables exported as images
tables/     Descriptive and OR tables exported as Word/Excel/CSV files
```

Raw data extracts are read from a shared, access-restricted location
(`/opt/datos_compartidos/vacunas_data/`) and are not distributed with this
repository. The `Rfiles/`, `data/`, and rendered HTML outputs are excluded from
version control via `.gitignore`.

## Analysis workflow

The notebooks in `analysis/` are run in this order, each consuming the dataset
produced by `01_dataset.Rmd`:

```
01_dataset.Rmd  →  02_tables.Rmd
                   03_modeling.Rmd
                   03_modeling_matching.Rmd  (optional, exploratory)
```

1. **`01_dataset.Rmd` — Cohort construction and dataset assembly**
   Loads and harmonizes the raw extracts, then:
   - Identifies infection episodes and reinfections (90-day rule).
   - Applies the exclusion criteria (out-of-period PCR dates; invalid sex;
     age under 12 years; four or more vaccine doses; 12–17-year-olds with
     three doses; conflicting vaccine records on the same date).
   - Orders vaccine doses by administration date and classifies vaccination
     history by number of doses and brand combination.
   - Derives the outcomes (hospitalization, ICU admission, 30-day mortality
     and the composite `clinical_event`), the variant period of each infection
     and the bands of time since the most recent immunization.
   - Prints the flowchart counts (Figure 1).
   - **Output:** `Rfiles/final_dataset_brands_2026.rds` (one row per
     infection episode) and `tables/flowchart_counts_2026.csv`.

2. **`02_tables.Rmd` — Descriptive tables**
   - Table 1 (characteristics of infection episodes by CSO), in manuscript
     format (`tables/table1_manuscript_2026.csv/.docx`).
   - Supplementary Tables S5–S7 (episodes by regimen, variant period and age
     group; characteristics by regimen; observed CSO by regimen and period),
     with small-cell suppression (counts 1–4) and secondary suppression.
   - **Input:** `Rfiles/final_dataset_brands_2026.rds`; **output:**
     `tables/`.

3. **`03_modeling.Rmd` — GAMs**
   - The three dose-specific GAMs; OR tables (`data/OR_*_2026.csv`,
     images in `figures/OR/` and editable Word tables in `tables/`) and
     forest plots (`figures/Forest_plot/`), for "reduced" (regimen and time
     since immunization) and "all variables" displays of the same models.
   - Smooth effect of time since the most recent immunization with change
     points, and smooth effect of age (`figures/GAM_plot/`).
   - **Input:** `Rfiles/final_dataset_brands_2026.rds`.

4. **`03_modeling_matching.Rmd` — Exploratory analyses (not in the manuscript)**
   Direct comparisons between heterologous and homologous regimens within the
   same GAM, in the full population and in restricted populations (Omicron
   period, age 60–64 and 60–69 at infection), positivity tables and age-band
   interactions. Its outputs are not part of the manuscript.

## Notebooks and manuscript items

| Notebook | Outputs | Manuscript items |
|---|---|---|
| `01_dataset.Rmd` | `Rfiles/final_dataset_brands_2026.rds`; `tables/flowchart_counts_2026.csv` | Figure 1 (flowchart counts); study population, reinfection and outcome counts in the text; ICD-10 codes of COVID-19 hospitalization (Supplementary Table 1) |
| `02_tables.Rmd` | `tables/table1_manuscript_2026.csv/.docx`; `tables/Supplementary_Tables_S5_S7_2026.docx/.xlsx` | Table 1; Supplementary Tables 5–7 |
| `03_modeling.Rmd` | `data/OR_vac{1,2,3}shot_{reduced,all}_2026.csv`; `figures/OR/tbl_gam_1spline_*_2026.png`; `tables/Supplementary_Tables_S2_S4_OR_2026.docx`; `figures/Forest_plot/fp_gam_1spline_*_2026.png`; `figures/GAM_plot/*_breakpoints_2026.png`; `figures/GAM_plot/GAM_vac_*_2spline_age_2026.png` | Figures 2–4 (forest plots); Supplementary Tables 2–4 (OR tables); Supplementary Figures 1–3 (time since the most recent immunization); Supplementary Figures 4–6 (age) |
| `03_modeling_matching.Rmd` | CSV files in `data/` (time-stamped) | None (exploratory) |

## Key derived variables

- `vac_1shot`, `vac_2shot`, `vac_3shot` — vaccination regimen by number of
  doses and brand combination (reference: `None`, unvaccinated).
- `ultima_inmun_infecc_dias` / `ultima_inmun_infecc_grouped` — days (and
  bands: 14–50, 51–125, 126–180, 181–247, >247) between the most recent
  immunizing event (vaccination or prior infection) and the index infection.
- `clinical_event` — composite severe outcome (hospitalization, ICU admission
  or 30-day mortality).
- `mortality30d` — death within 30 days of the index infection.
- `variant_period` — predominant circulating SARS-CoV-2 variant at the time
  of infection.

## Software

R 4.5.2. Main packages: `mgcv` 1.9.3, `data.table` 1.17.8, `dtplyr` 1.3.1,
`dplyr` 1.1.4, `tidyr` 1.3.1, `lubridate` 1.9.4, `janitor` 2.2.1, `vroom`
1.6.5, `rio` 1.2.3, `tableone` 0.13.2, `flextable` 0.9.12, `officer` 0.7.5,
`kableExtra` 1.4.0, `knitr` 1.50, `rmarkdown` 2.29, `ggplot2` 3.5.2,
`webshot` 0.5.5 (with PhantomJS), `magick` 2.8.7, `writexl` 1.5.4,
`summarytools` 1.1.4, `gtsummary` 2.3.0.

## Data availability

The data are available from the data owner upon reasonable request. No
patient-level data are included in this repository; it contains code only.
Raw data extracts (PCR results, vaccination records, hospital discharge
records, population registries) originate from restricted-access health
administration sources. Paths to these sources are referenced directly in
`01_dataset.Rmd` for provenance and reproducibility within the originating
institution; they cannot be resolved outside that environment.
