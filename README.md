# Computational Assessment of TLNRD1 as a Candidate Cancer Target: Cancer Cell Dependency, Cancer-Normal Selectivity and Structural Druggability

**Author:** Shad Khan
**Course:** BSc Life Sciences with Computer Applications, Jamia Millia Islamia, New Delhi
**Project dates:** 
**Status:** [In progress]

---

## 1. Summary

[2-3 sentences. What question did you ask, how did you approach it, and what was the main result? Write the final version at the end of the project.]

Example structure: *This project uses public cancer, normal-tissue and protein-structure data to ask whether TLNRD1 is worth testing as a cancer drug target. It checks expression and survival, cancer cell dependency, differences between tumour and normal cells (including blood vessel cells), and whether the protein structure has a druggable pocket. Overall, the evidence [supports / partly supports / does not support] further lab testing.*

## 2. Background

- **TLNRD1** (Talin Rod Domain Containing 1) is an actin-bundling protein that has been linked to filopodia formation and cell migration.
- Some studies link TLNRD1 to cancer cell growth, migration and invasion (for example in bladder and liver cancer) and to survival in some cancers.
- TLNRD1 also has normal roles in healthy cells, including a proposed role in the CCM complex and in blood vessel (endothelial barrier) integrity. This is a safety concern for any drug that blocks it.

**Main question:** Is there enough computational evidence to justify testing TLNRD1 as a cancer drug target in the lab?

## 3. Aims and hypotheses

| Aim | Question | Hypothesis |
|---|---|---|
| 1. Cancer dependency | Is TLNRD1 higher in tumours, linked to worse survival, and needed by cancer cells? | TLNRD1 is higher in some cancers, and some cancer cell lines depend on it. |
| 2. Selectivity | Could TLNRD1 be blocked in tumours without harming healthy tissue, especially blood vessels? | Its cancer-related function and its vessel-related function use different parts of the protein. |
| 3. Druggability | Does the 3D structure have a pocket a drug could bind? | At least one pocket exists, and it differs from the one in the related protein talin. |

Each hypothesis can be wrong. A negative result is still a valid result.

## 4. Repository structure

```
.
├── README.md
├── WEEKLY_LOG.md              # weekly progress notes
├── requirements.txt           # Python packages and versions
├── data/
│   ├── raw/                   # untouched downloads
│   └── processed/             # cleaned data
├── notebooks/
│   ├── 01_expression_survival.ipynb
│   ├── 02_mutation_dependency.ipynb
│   ├── 03_coexpression_pathways.ipynb
│   ├── 04_selectivity.ipynb
│   └── 05_structure_druggability.ipynb
├── figures/                   # final plots and images
├── results/                   # tables and scoring sheet
└── report/                    # final report and slides
```

| Notebook | Aim |
|---|---|
| 01, 02, 03 | Aim 1 (cancer dependency) |
| 04 | Aim 2 (selectivity) |
| 05 | Aim 3 (druggability) |

## 5. Data sources

| Database | Used for | Version / release | Date downloaded | Link |
|---|---|---|---|---|
| GEPIA2 | Tumour vs normal expression, survival | [add] | [add] | [add] |
| UALCAN | Expression across cancers | [add] | [add] | [add] |
| Human Protein Atlas | Tissue and single-cell expression | [add] | [add] | [add] |
| TCGA via UCSC Xena | Expression data for Python analysis | [add] | [add] | [add] |
| cBioPortal | Mutations and copy number | [add] | [add] | [add] |
| DepMap | CRISPR dependency scores | [add release, e.g. 2x Qx] | [add] | [add] |
| GTEx | Normal tissue expression | [add] | [add] | [add] |
| CELLxGENE / HPA single cell | Endothelial vs tumour cells | [add] | [add] | [add] |
| RCSB PDB | Structures 6XZ3 and 6XZ4 | n/a | [add] | [add] |
| AlphaFold DB | Predicted structure (UniProt ID: [add]) | [add] | [add] | [add] |
| STRING | Protein interaction network | [add] | [add] | [add] |

Large files are not uploaded to this repository. To download them, see `data/README_data.md` [create this file with download steps].

## 6. Tools and software

- Python [version]
- Packages: pandas, numpy, matplotlib, seaborn, lifelines, gseapy, biopython (exact versions in `requirements.txt`)
- Structure tools: PyMOL or ChimeraX [version], fpocket [version], P2Rank [version], CASTp (web)
- Optional: AutoDock Vina [version] (docking is exploratory only)

## 7. How to reproduce

```bash
# 1. Clone the repository
git clone [your repository link]
cd [repository name]

# 2. Create an environment and install packages
python -m venv env
source env/bin/activate        # on Windows: env\Scripts\activate
pip install -r requirements.txt

# 3. Download the data (see data/README_data.md)

# 4. Run the notebooks in order: 01 -> 02 -> 03 -> 04 -> 05
jupyter notebook
```

**Steps done with web tools** (these cannot be fully scripted, so the settings are listed here):
- [Tool name]: [cancer types, cutoffs and options you chose]

## 8. Methods summary

- **Cancer types tested:** [list, and why they were chosen]
- **Dependency cutoff:** DepMap gene-effect score below -0.5 counted as "dependent" (change this line if you use another cutoff)
- **Survival groups:** [how you split high vs low TLNRD1, for example median]
- **Statistics:** [tests used, and multiple-testing correction (FDR) across cancer types]
- **Pocket prediction:** [tools and settings]

## 9. Key results



**Scoring table**

| Check | Result | Rating |
|---|---|---|
| Higher in tumours, linked to survival | [add] | [green / yellow / red] |
| Cancer cells depend on it | [add] | [green / yellow / red] |
| Selective targeting looks possible | [add] | [green / yellow / red] |
| Druggable pocket found | [add] | [green / yellow / red] |

**Conclusion:** 

## 10. Limitations



## 11. Next steps


## 12. References


## 13. Licence and contact
