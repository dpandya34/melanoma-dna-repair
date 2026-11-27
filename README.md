# How many melanomas are truly DNA-repair deficient?

A multi-omic look at PARP inhibitor targets in TCGA melanoma, with ovarian and breast cancer as positive controls.

**Author:** Divyaan Pandya, UC San Diego

![Evidence funnel](figures/fig7_funnel.png)

## Summary

PARP inhibitors work in tumors that have lost homologous recombination (HR) DNA repair. Gene-panel counts suggest that many melanomas could qualify, because HR genes are often mutated in melanoma. I tested how many melanomas show real HR loss in the TCGA PanCancer Atlas melanoma cohort, using mutations, copy number, RNA, DNA methylation and a genome-wide HR deficiency (HRD) "scar" score, and I ran the same pipeline on ovarian and breast cancer as positive controls.

**Main findings**

1. **40.0%** of 440 melanomas carry a mutation in at least one of 12 HR genes, but only **8.9%** carry a protein-truncating one, and HR mutations rise from **10.2%** to **72.1%** from the lowest to the highest third of mutation burden. Most are UV passenger mutations.
2. After correcting for tumor purity, **40%** of truncating HR mutations (16 of 40) look subclonal, so they cannot be driving the tumor.
3. Only **22 of 363** melanomas (**6.1%**) have lost both copies of an HR gene, mostly ATM (13). Only **5 (1.4%)** have a BRCA-pathway lesion (BRCA1, BRCA2, PALB2, RAD51C or RAD51D lost, or BRCA1 silenced by methylation).
4. Only **2.6%** of melanomas reach the HRD score cut-off of 42, against **55.5%** of ovarian and **18.9%** of breast cancers. Tumors with one damaged copy show no extra scarring (median 17.5 vs 16); tumors with both copies lost do (27.5, p = 0.001).
5. The pipeline works where HR loss is expected: it finds BRCA-pathway lesions in **21.4%** of ovarian and **6.4%** of breast cancers (without inherited mutations), and in all three cancers these tumors have higher HRD scores.
6. HR status is not linked to melanoma survival in any model.
7. The single most convincing case is **TCGA-ER-A3ET-06**: BRCA1 promoter methylated, BRCA1 RNA strongly reduced (z = -2.49), HRD score 66, low mutation burden.

**Conclusion:** roughly 1 to 3% of melanomas, not 40%, look like plausible PARP inhibitor candidates. Selecting melanoma patients by HR-gene mutation alone would mostly pick passenger mutations; a functional test such as an HRD score is needed.

## Results in one table

| Measure | Melanoma | Ovarian | Breast |
|---|---|---|---|
| Tumors (mutation + copy number) | 363 | 398 | 996 |
| Any HR-gene mutation | 41.6% | 20.1% | 12.8% |
| Truncating HR mutation | 9.4% | 9.3% | 4.3% |
| Biallelic HR loss | 6.1% | 12.8% | 8.9% |
| BRCA1 promoter methylated | 0.6% | 13.6% | 2.8% |
| BRCA-pathway lesion | 1.4% | 21.4% | 6.4% |
| Median TMB (mutations/Mb) | 16.8 | 2.3 | 1.4 |
| Median HRD score | 17 | 44 | 21 |
| HRD score of 42 or more | 2.6% | 55.5% | 18.9% |

![Positive control](figures/fig5_positive_control.png)

## What the notebook does

| Section | Question |
|---|---|
| 1 | How often are 12 HR genes mutated, and how many mutations truncate the protein? |
| 2 | Do HR mutations just follow mutation burden (UV passengers)? |
| 3 | Are truncating mutations in most tumor cells (purity-adjusted VAF)? |
| 4 | Are both copies lost, or is BRCA1 silenced by methylation? RNA check |
| 5 | Do these tumors carry the HRD genomic scar (LOH + TAI + LST)? |
| 6 | Positive control: same pipeline on ovarian and breast cancer |
| 7 | Melanoma subtypes (BRAF / RAS / NF1 / Triple-WT) and strongest candidates |
| 8 | Overall survival (Kaplan-Meier, Cox adjusted for TMB and age) |
| 9 to 14 | Summary figure, results table, findings, discussion, limitations, methods, references |

## How to run

Open `Melanoma_DNA_repair_full_analysis.ipynb` in Google Colab and choose Runtime > Run all (about 2 to 3 minutes). All data download live from the public cBioPortal API and the Knijnenburg et al. 2018 HRD score file, so no files need to be uploaded. To run locally: `pip install -r requirements.txt`, then run the notebook in Jupyter. Figures are written to `figures/`.

## Data sources

- TCGA PanCancer Atlas studies via cBioPortal: `skcm_tcga_pan_can_atlas_2018`, `ov_tcga_pan_can_atlas_2018`, `brca_tcga_pan_can_atlas_2018`
- HRD scores and tumor purity: Knijnenburg et al., *Cell Reports* 2018 (GDC PanCan-DDR-2018), via the GerkeLab/TCGAhrd mirror

## Main limitations

No germline data; gene-level copy number misses copy-neutral LOH; the HRD cut-off of 42 was set in breast and ovarian cancer; purity-adjusted VAF ignores local copy number; small groups; subtypes rebuilt from mutation data; patients treated before modern immunotherapy. Full list in Section 13 of the notebook.
