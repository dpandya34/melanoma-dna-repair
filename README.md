# DNA-repair gene loss in melanoma (TCGA)

How common is real homologous-recombination (HR) DNA-repair loss in melanoma, is it real or a side effect of UV-driven mutation load, and does it affect survival? Relevant to PARP inhibitor use in melanoma.

**Data:** TCGA Skin Cutaneous Melanoma PanCancer Atlas (440 tumors), via the cBioPortal API: mutations, copy number, RNA expression and DNA methylation.
**Tools:** Python, pandas, matplotlib, SciPy, lifelines.

**Key findings**
- 40% of tumors have any HR-gene mutation, but only 8.9% have a truncating (gene-breaking) one, and most of those sit in a minority of tumor cells (median VAF 0.14).
- HR mutations pile up in hypermutated tumors (72% in the top TMB third vs 10% in the bottom), so most are likely UV passengers.
- Only 6.1% of tumors lose both copies of an HR gene (mostly ATM), and only about 1% show a convincing BRCA-pathway lesion (biallelic BRCA2/PALB2/RAD51C or BRCA1 promoter methylation).
- Neither truncating nor biallelic HR loss changes survival (Cox HR 0.97 and 1.13, both non-significant).

**Run it:** open `Melanoma_DNA_repair_full_analysis.ipynb` in Google Colab and choose Runtime > Run all.

Author: Divyaan Pandya, UC San Diego
