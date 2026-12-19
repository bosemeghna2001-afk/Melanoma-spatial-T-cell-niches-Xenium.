# Melanoma-spatial-T-cell-niches-Xenium.
Spatial reanalysis of a primary dermal melanoma (10x Xenium, 382-gene panel, 87,477 cells): cytotoxic and memory T cells occupy distinct niches — a CXCL10-high myeloid compartment at the tumour and a CCL19-organised lymphoid aggregate 150 µm away.

## Motivation

Bulk and single-cell transcriptomics can say how much T-cell infiltration a tumour has, but not where those cells are. "T-cell exclusion" is usually inferred from abundance rather than measured as distance. In situ transcriptomics records each cell's position, so the question can be asked directly: **how far is each T cell from the nearest tumour cell, and does that differ by T-cell subset?**

## Data

[Human Skin Preview Data — Xenium Human Skin Gene Expression Panel with Custom Add-On](https://www.10xgenomics.com/datasets/human-skin-preview-data-xenium-human-skin-gene-expression-panel-add-on-1-standard) (10x Genomics, CC BY 4.0). Primary dermal melanoma, FFPE, Xenium Onboard Analysis 1.7.0.

- 382 targeted genes (282 pre-designed + 100 custom add-on covering chemokines, cytokines and immune subtype markers), plus 160 control features
- 87,499 segmented cells over a 5.8 × 2.7 mm section
- Cell boundaries are DAPI nuclei expanded by 15 µm, truncated on contact

## Quality control

The panel's negative control probes and unassigned codewords give a direct false-positive estimate, with no single-cell RNA-seq equivalent:

| | counts per feature |
|---|---|
| real genes | 35,456 |
| control features | 7.6 |

Overall control rate **0.009%** — a detected transcript is almost certainly real.

Median 122 transcripts and 56 genes per cell. 22 cells dropped (<10 transcripts or <5 genes). **1,187 cells with area >500 µm² were flagged rather than removed**: large cells concentrate at tissue margins, where nucleus expansion runs unimpeded for lack of neighbours, so deleting them would have removed a region rather than a random sample. Their effect is tested below.

## Cell type annotation

Leiden clustering on 20 principal components (382 genes, no HVG selection, no batch correction — one section), then subclustering of the immune–stromal compartment, where T cells do not separate at the global level.

| cell type | n |
|---|---|
| melanoma | 24,124 |
| fibroblast | 6,748 |
| T memory | 4,798 |
| myeloid | 4,705 |
| keratinocyte | 4,424 |
| B cell | 3,966 |
| T cytotoxic | 3,951 |
| T TIGIT⁺ | 3,347 |
| endothelial | 1,903 |

T subsets were kept separate rather than merged: cluster 9 is IL7R/TCF7/GZMK memory, cluster 5 is CD8A/GZMA/PRF1 cytotoxic, cluster 7 is TIGIT-high CD4.

**Detection is not evidence in Xenium.** 48% of all cells carried at least one CD3 transcript, which no melanoma section contains as T cells — transcripts cross drawn boundaries. Magnitude, not presence, was used throughout.

## Results

### 1. Cytotoxic and memory T cells occupy different niches

Distance from each cell to the nearest melanoma cell. Null distribution from 1,000 permutations of cell-type labels **among non-tumour cells only**, holding tumour positions fixed — so the test is not confounded by the tumour's own density.

| cell type | median distance | z |
|---|---|---|
| **T cytotoxic** | **40 µm** | −23.2 |
| myeloid | 50 µm | −23.4 |
| fibroblast | 167 µm | +12.5 |
| T TIGIT⁺ | 169 µm | +9.5 |
| endothelial | 189 µm | +10.1 |
| **T memory** | **190 µm** | +18.0 |
| keratinocyte | 241 µm | +29.5 |

Null median 130 µm; all p < 0.002 (floor set by 1,000 permutations).

Neighbourhood enrichment agrees independently: T memory ↔ T TIGIT⁺ z = +169.5, but T memory ↔ T cytotoxic z = **+0.2** — no association between two populations of T cells. T cytotoxic ↔ myeloid z = +101.8.

**Merging the subsets would have given a median near the null and shown nothing.**

### 2. The proximity is not segmentation bleed

Cells inside a tumour mass pick up tumour transcripts, so a cytotoxic label near tumour could be a mislabelled tumour cell. The test is whether tumour-proximal cytotoxic cells carry a genuine T-cell transcriptome:

| distance to tumour | n | median T-marker transcripts |
|---|---|---|
| <25 µm | 1,453 | 4 |
| 25–50 µm | 695 | 4 |
| 50–100 µm | 463 | 5 |
| 100–200 µm | 552 | 5 |
| >200 µm | 788 | 5 |

Flat. Cells called cytotoxic inside the tumour express CD3D/E/G, CD8A and LCK as strongly as those 200 µm away. Bled transcripts would produce a gradient.

### 3. Robust to the segmentation flag

| cell type | all cells | excluding flagged large cells |
|---|---|---|
| T cytotoxic | 40.0 µm | 40.0 µm |
| T memory | 189.9 µm | 189.8 µm |
| myeloid | 49.7 µm | 49.5 µm |
| fibroblast | 167.2 µm | 141.9 µm |

Only fibroblasts shift, consistent with their marginal location.

### 4. The two niches have different chemokine fields

Chemokine expression averaged over each cell's spatial neighbours (30 µm radius graph):

| | T cytotoxic | T memory | fold |
|---|---|---|---|
| CCL19 | 0.046 | 0.302 | 6.6× |
| CXCL10 | 0.743 | 0.285 | 2.6× |
| CXCL12 | 0.243 | 0.319 | 1.3× |

All p < 1e-80 (Mann–Whitney), though with ~4,000 cells per group the effect sizes carry the argument, not the p-values.

Tissue-level gradients agree: CXCL10 falls from 0.66 to 0.36 with distance from tumour, CXCL12 rises from 0.25 to 0.66. CXCL10 is produced mainly by myeloid cells (1.02) and cytotoxic T cells (0.91); CXCL12 by fibroblasts (0.84) and endothelium (0.75).

So the tumour-proximal niche is an IFN-induced CXCL10 field maintained by myeloid cells, and the distal niche is a CCL19-organised lymphoid aggregate containing memory and TIGIT⁺ T cells with B cells.

## Controls that failed, and why

Two controls were run before the one reported above. Both were flawed, and the way they failed is worth recording.

**Attempt 1 — exclude cells containing any melanoma transcript.** The intention was to remove cells whose T-cell label might come from tumour contamination. Under this filter the cytotoxic median moved from 40 µm to 125.7 µm, close to the null, which looks like the finding collapsing.

It isn't. The filter is **circular**: a T cell genuinely sitting inside a tumour mass will almost certainly pick up a tumour transcript through boundary expansion, so "contains no melanoma transcript" is nearly the same condition as "is not near tumour". The filter removes the artefact and the true signal together, and would push the number toward the null whichever hypothesis is correct.

**Attempt 2 — compare the filtered subsets to each other.** Clean cytotoxic cells sat at 125.7 µm against clean memory at 204.4 µm, still 79 µm apart, which seemed to rescue the comparison. But the filter retains:

| | retained | fraction |
|---|---|---|
| T cytotoxic | 1,208 / 3,951 | 31% |
| T memory | 4,263 / 4,798 | 89% |

So "clean cytotoxic" means the most distant third of them, while "clean memory" is nearly all of them. The comparison is between a distance-selected subset and an unselected one, and the 79 µm gap is not interpretable.

**What the working control does differently.** The T-marker gradient test (Results 2) conditions on nothing caused by proximity. It asks whether tumour-proximal cells carry a genuine T-cell transcriptome, and the two hypotheses predict opposite answers: real T cells give a flat profile, contaminated tumour cells give a declining one. A control is only useful when it can come out either way.

## What is *not* claimed

- **Not a mature tertiary lymphoid structure.** CCL19 and CXCL12 support an organised lymphoid aggregate, but CXCL13 shows no neighbourhood enrichment (0.136–0.160 across all T subsets), and CXCL13 is what builds a B-cell follicle. "Lymphoid aggregate", not "TLS".
- **The CXCL12 contrast is weak** at the level of individual T-cell neighbourhoods (1.3×), despite a clear tissue-level gradient.
- **T-cell annotation is conservative, not exhaustive.** Additional T cells remain within mixed immune–stromal clusters. The result compares two well-separated populations; it does not partition the whole T compartment.
- **One section, one donor.** Everything here is descriptive.
- Segmentation is nucleus expansion, not membrane-based; transcript assignment errors are bounded but real.

## Figure

![T-cell niches in melanoma](Bose_melanoma_Txenium.png)

**a**, Tumour cells with cytotoxic and memory T cells overlaid. **b**, Cumulative distribution of distance to nearest tumour cell; dotted line marks the permutation null median. **c**, T-marker transcripts per cytotoxic T cell by distance to tumour; the absence of a gradient indicates genuine T-cell transcriptomes rather than bled transcripts.

## Reproducing

`Melanoma_Xenium_T_niches.ipynb` runs end to end in Google Colab from the public 10x bundle. Requires `scanpy`, `squidpy`, `zarr`, `remotezip`, `igraph`, `leidenalg`.

Note: the Xenium Explorer subset bundle (625 MB) carries every cell but stores the count matrix without gene names; `cell_feature_matrix.h5` is extracted from the full 3.78 GB archive by HTTP range request rather than downloading it.

## Author

Meghna Bose — M.Sc. Life Sciences, Jawaharlal Nehru University, New Delhi
