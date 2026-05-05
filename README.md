# Single Cell and Spatial Transcriptomics Data Analysis

This repository contains my jupyter notebooks for the Spatial Omics Data Analysis course hosted by [CNGB](https://db.cngb.org/) and [BGI](https://www.bgi.com/global) between Sept. 2023 - Dec. 2023.

## Course structure

The course contains lectures on single cell and spatial omics analysis and accompanying homeworks. This repository contains my homework notebooks that perform cell clustering, cell type annotation, cell-cell communication, and cell trajectory inference analyses. The data used for the analyses are not stored in this repository. They can be downloaded inside the notebooks.

See [course materials at this link](https://docs.qq.com/doc/DUnpnZ25vV052ZXVr), including slides, links to lectures, and Q&As (all in Chinese).

Representative figures are demonstrated below for personal reference. Refer to the notebooks for the full analysis code and notes.

---

## Clustering

![Figure 1](assets/figure_1.png)

**A.** The tissue section image accompanying the mouse brain spatial transcriptomics data.  
**B.** UMAP dimension reduction + Leiden clustering of the cells with `scanpy`.  
**C.** Viewing the cell clusters on their spatial locations.  
**D.** Spatially differentially expressed genes (2 displayed).  

---

## Spatial Cell Type Annotation

![Figure 2](assets/figure_2.png)

**A.** (Left) The spatial cell clusters, (Right) Single cell RNA-seq data with cell types labeled. They will be used to label cell types for the spatial data.  
**B.** ***Mapping*** the cell types in the scRNA data to the spatial cells (only a section shown) using `Tangram`.  
**C.** Since scRNA data have higher resolution than spatial data, each *spot* in spatial data can contain multiple single cells. This step ***deconvolves*** the spot into multiple cell types using `Tangram`. The result (of a section) is shown.  

---

## Cell-Cell Communication

> This section uses spatial transcriptomic data from a breast cancer tissue section.

![Figure 3](assets/figure_3.png)

**A.** Cell types on the tissue section, provided in the data.  
**B.** Ligand-receptor (LR) analysis (with `stlearn` and connectomeDB). The top 500 LR pairs (X) ranked by the number of significant spots (Y) is shown.  
**C.** The LR pair with the highest number of significant spots is `CXCL12_ITGAV`. Its LR scores (panel 1), p values (panel 2), adjusted p values (panel 3), and -log10 of adjusted p values (panel 4) on the spots of tissue section are displayed.  
> *The interaction between CXCL12 (also known as SDF-1) and ITGAV (Integrin Subunit Alpha V, typically part of $`\alpha_v\beta_3`$ or $`\alpha_v\beta_5`$) plays a critical role in cellular adhesion, migration, and survival, particularly within the tumor microenvironment and hematopoietic system. See [reference](https://www.nature.com/articles/ncomms13500)*.  

**D.** Filtering for only the significant spots and displaying on tissue slide. Color encodes ligand expression, receptor expression, or both. Cell types of the spots are also labeled. Result shows that stroma cells express CXCL12, and basal-like cells express ITGAV.  
**E.** With LR interactions and their significance, we can analyze cell-cell communication. The chord diagram visualizes communication between different cell types.  

---

## Trajectory Inference

> This section uses data from the [Packer et al. 2019 paper](https://www.science.org/doi/10.1126/science.aax1971), which studied *C. elegans* embryogenesis with scRNA-seq, an ideal dataset for cell lineage inference.

![Figure 4](assets/figure_4.png)

**A.** Visualization of the data and cell types with UMAP dimension reduction (`monocle3`).  
**B.** Visualization of genes that vary in expression during embryo development.  
**C.** Assign cells into clusters in the UMAP space. Each cluster will become a separate trajectory.  
**D.** Development trajectories inferred for the cells.  
**E.** Predicted pseudotime of development.  
**F.** Some identified differentially expressed genes along the development trajectory.  

---