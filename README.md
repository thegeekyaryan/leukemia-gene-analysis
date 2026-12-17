# Gene expression in ALL and AML leukemia

Which genes differ between acute lymphoblastic leukemia (ALL) and acute myeloid leukemia (AML)?

## Data
[Golub et al. gene expression dataset](https://www.kaggle.com/datasets/crawford/gene-expression) (Kaggle).

- Discovery set: 38 patients (27 ALL, 11 AML)
- Check set: 34 patients (20 ALL, 14 AML)

## Method
- Clipped values to 100–16,000, applied a log2 transformation and removed control probes
- Compared genes with Welch's t-test and Benjamini-Hochberg correction
- Visualised results with a volcano plot, bar chart, clustered heatmap and PCA
- Checked the strong genes in the second group of patients

## Results
- 6,038 genes tested; 613 had q < 0.05
- 283 also had at least a 2x difference
- Higher in AML: Cystatin C, Interleukin 8
- Higher in ALL: MB-1, TCL1
- In the check set, 272 of the 283 genes differed in the same direction, and 123 still by at least 2x

## Limitations
The dataset is small and old. A difference in expression does not show that a gene causes cancer. This is a learning project, not a diagnostic tool.

## Run it
Open `leukemia_gene_analysis.ipynb` on Kaggle, attach the dataset and select **Run All**.

---
Built with AI assistance.
