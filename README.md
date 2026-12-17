# The Usual Suspects

**Testing whether substance use, depression, and treatment access explain the veteran psychological distress gap**

UC Berkeley MIDS · DATASCI 203: Statistics for Data Science · Spring 2026
Team: Ken Isaka, Gabriel Brighty, David Stroud

📄 **[Read the final report (PDF)](reports/final_report.pdf)**

---

## The question

Veterans die by suicide at about 1.5 times the rate of the general population. The usual explanation points to three risk factors: substance use disorder (SUD), depression, and limited access to mental health treatment.

We asked: **does the association between veteran status and psychological distress shrink once we control for those "usual suspects"?** If it doesn't, the gap likely comes from military-specific experiences that national surveys don't measure.

## Data

- **Source:** [2024 National Survey on Drug Use and Health (NSDUH)](https://www.samhsa.gov/data/data-we-collect/nsduh-national-survey-drug-use-and-health/datafiles), public use file, from SAMHSA
- **Population:** U.S. adults 18+ (civilian, non-institutionalized)
- **Outcome:** Kessler-6 (K6) psychological distress score, 0–24 (`KSSLR6MAX`)
- **Predictor:** Veteran status, any prior U.S. military service (`SERVICE`)
- **Sample:** 47,274 adults after cleaning, split 30/70 into exploration and confirmation sets (`set.seed(2026)`). All reported results use the confirmation set only: **N = 33,092, including 1,685 veterans.**

## Approach

Five survey-weighted linear regressions (`survey::svyglm`) using NSDUH's person weights, strata, and clusters (`ANALWT2_C`, `VESTR_C`, `VEREP`). Each model adds one layer of controls so we can watch how the veteran coefficient changes:

| Model | Adds | Veteran coefficient (SE) |
|---|---|---|
| 1 | Veteran status only | −1.084 (0.241)\*\*\* |
| 2 | + Demographics (age, sex, race, education, marital status, employment) | 0.347 (0.229) |
| 3 | + Past-year major depressive episode (MDE) | 0.091 (0.208) |
| 4 | + Any past-year substance use disorder | 0.131 (0.209) |
| 5 | + Past-year mental health treatment | 0.068 (0.181) |

\*\*\* p < 0.01. Design-based standard errors.

## Key findings

- **Unadjusted, veterans report *lower* distress** than non-veterans (about 1.1 K6 points).
- **That difference is explained by demographics.** Veterans are older and more likely to be male, and both groups have lower distress. After demographic controls, the veteran coefficient flips sign and is no longer statistically significant.
- **The veteran coefficient stays small and non-significant** as depression, SUD, and treatment are added.
- **Depression dominates.** A past-year major depressive episode is associated with about 8 more K6 points in the full model, the largest effect by far. SUD adds about 2.3 points. Treatment is associated with about 3.7 more points, which reflects that more distressed people seek care, not that treatment causes distress.

## Conclusion

The "usual suspects" don't explain a veteran distress gap in this data. Once demographics are accounted for, veterans and non-veterans show no meaningful difference in K6 distress, and adding depression, substance use, and treatment access doesn't change that.

Yet veterans still die by suicide at higher rates. That suggests the factors that matter are ones national surveys like NSDUH don't capture: combat exposure, traumatic brain injury, military sexual trauma, and other experiences unique to military service. Future research on veteran suicide prevention should measure those directly.

## Limitations

- NSDUH excludes active-duty military, institutionalized people, and unsheltered homeless people.
- It has no measures of combat exposure, PTSD severity, traumatic brain injury, or military sexual trauma.
- The data are cross-sectional, so the results are descriptive associations, not causal effects.
- K6 is a screening tool for distress, not a clinical diagnosis.

## Reproduce the analysis

Requires R 4.5.2 and RStudio.

1. Clone this repo and open `final_project.Rproj`.
2. Install packages: `renv::restore()`
3. Download the 2024 NSDUH public use file in R format from SAMHSA (link above). Save it as `data/raw/NSDUH_2024.Rdata`. The file name is case-sensitive on Linux.
4. Knit `notebooks/01_data_prepartion_GB.Rmd`. This cleans the data and writes the exploration and confirmation sets to `data/clean/`.
5. Knit `reports/final_report.Rmd` to produce the report.

Data files are not stored in this repo.

## Repository structure

```
├── reports/
│   ├── final_report.Rmd     <- Final report source
│   └── final_report.pdf     <- Final report
├── notebooks/               <- Data prep, exploration, and modeling notebooks
├── data/                    <- Raw and cleaned data (not tracked; see above)
├── working/                 <- Project proposal
├── src/                     <- Helper code
└── renv.lock                <- Pinned R package versions
```

---

*This README was drafted with AI assistance from my original notebook, presentation and analysis.*
