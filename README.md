# DNA-repair gene mutations in melanoma (TCGA)

How common are homologous-recombination (HR) DNA-repair gene mutations in melanoma, are they real or a side effect of UV-driven mutation load, and do they affect survival? Relevant to PARP inhibitor use in melanoma.

**Data:** TCGA Skin Cutaneous Melanoma PanCancer Atlas (440 tumors), via the cBioPortal API.
**Tools:** Python, pandas, matplotlib, SciPy, lifelines.

**Key findings**
- 40% of tumors have any HR-gene mutation, but only 8.9% have a truncating (gene-breaking) one.
- HR mutations pile up in hypermutated tumors (72% in the top TMB third vs 10% in the bottom), so most are likely UV passengers.
- Truncating HR mutations show no survival difference (Cox HR 0.97, p = 0.91, adjusted for TMB and age).

**Run it:** open `Melanoma_DNA_repair_full_analysis.ipynb` in Google Colab and choose Runtime > Run all.

Author: Divyaan Pandya, UC San Diego
