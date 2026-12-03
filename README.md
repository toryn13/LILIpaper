# LILIpaper
## RNAseq
 **Exploratory.** This is adipose RNA-seq from a Life (lifestyle) vs Lira
  (liraglutide) study, sampled at visits 3, 8 and 10. The paper's conclusions do not
  rest on this dataset. It was reported as exploratory.
* **RNA quality was low**, as stated in the paper. Expect noisy libraries and
  modest power. Treat individual DE genes as leads to follow up, not findings.
* **Results depend on the low-count filter** (see the filter chunk). Changing how
  many low-expressed genes are kept changes the number of DE genes noticeably.
* **The analysis reported is limma-voom with `duplicateCorrelation`** (last chunk).
  The edgeR quasi-likelihood chunk was an exploratory comparison and was not used.
* **Files needed:** `T2.csv` (sample sheet) and `brc_counts2.csv` (counts, genes x
  samples, Entrez IDs in the first column). The R code can be found in `brc_voom_annotated.rmd`

## Olink proteomics

Olink NPX values are already on a log2 scale, ready for limma (no
transformation, no voom). Visits: V3 = week 0 (baseline), V8 = week 12 (end of
treatment), V10 = week 24 (end of washout).

** files needed: ** `cytokines.csv` and the Rmarkdown `olink_limma_fig.Rmd` the metadata is made
sample ID column
