# Compared Methods & Companion Tools

Summary of all seven benchmarked comparator methods evaluated alongside **PhenoAnchor** across simulated datasets, simulated GWAS, real tumor sections, mouse embryogenesis and three-dimensional brain atlases, together with companion upstream/validation tools.

> Machine-readable CSV: [`docs/tables/compared_methods.csv`](tables/compared_methods.csv)

## 1. Benchmarked Comparator Methods

| Method | Category | Version | Phenotype Input | Score Definition | Significance Call Rule | Repository | Citation & DOI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **LOG × a** | gene scoring | Baseline | Signed gene anchor (a) | Library-size-normalized log-expression weighted sum, standardized against 100 expression-matched controls | Empirical P from 25-bin expression-matched controls, two-sided BH FDR ≤ 0.05 | Implemented from formula | Foroutan et al., BMC Bioinformatics 19, 404 (2018); [doi:10.1186/s12859-018-2435-4](https://doi.org/10.1186/s12859-018-2435-4) |
| **RANK × a** | gene scoring | Baseline | Signed gene anchor (a) | Within-location rank-normalized expression weighted sum, standardized against 100 expression-matched controls | Empirical P from 25-bin expression-matched controls, two-sided BH FDR ≤ 0.05 | Implemented from formula | Foroutan et al., BMC Bioinformatics 19, 404 (2018); [doi:10.1186/s12859-018-2435-4](https://doi.org/10.1186/s12859-018-2435-4) |
| **Scanpy score_genes** | gene scoring | Scanpy v1.11.5 | Positive & negative gene lists in a | Positive-list minus negative-list score on log(1 + CP10k), standardized against controls | Empirical P from 25-bin expression-matched controls (199 in simulations, 99 in tissues), two-sided BH FDR ≤ 0.05 | [github.com/scverse/scanpy](https://github.com/scverse/scanpy) | Wolf et al., Genome Biol. 19, 15 (2018); [doi:10.1186/s13059-017-1382-0](https://doi.org/10.1186/s13059-017-1382-0) |
| **scDRS** | gene scoring | v1.0.2 | Signed gene weights (a) | Normalized polygenic score on log-normalized counts (library size & detected genes as covariates; 1,000 controls) | Native one-sided P value, BH FDR ≤ 0.05 | [github.com/martinjzhang/scDRS](https://github.com/martinjzhang/scDRS) | Zhang et al., Nat. Genet. 54, 1572–1580 (2022); [doi:10.1038/s41588-022-01167-z](https://doi.org/10.1038/s41588-022-01167-z) |
| **Scissor** | bulk projection | Seurat v4.4.0 | Bulk expression matrix & phenotype | Regularized regression coefficient linking bulk phenotype to spatial cells/locations | Native nonzero regression coefficient calls | [github.com/sunduanchen/Scissor](https://github.com/sunduanchen/Scissor) | Sun et al., Nat. Biotechnol. 40, 527–538 (2022); [doi:10.1038/s41587-021-01091-3](https://doi.org/10.1038/s41587-021-01091-3) |
| **SpaPheno** | bulk projection | 2026 release | Bulk & spatial cell compositions + bulk phenotype | Interpretable prediction score via cell2location (BRCA scRNA-seq reference or CRC Leiden signatures) or Leiden/NNLS (simulations) | Native positive and negative phenotype labels | [github.com/Duan-Lab1/SpaPheno](https://github.com/Duan-Lab1/SpaPheno) | Duan et al., Genome Med. 18, 67 (2026); [doi:10.1186/s13073-026-01645-7](https://doi.org/10.1186/s13073-026-01645-7) |
| **gsMap** | genetic spatial mapping | v1.73.8 | GWAS summary statistics (unannotated) | Spatial LDSC test statistic from gene specificity scores (1000G EUR LD scores) | Native one-sided P value, BH FDR ≤ 0.05 | [github.com/JianYang-Lab/gsMap](https://github.com/JianYang-Lab/gsMap) | Song et al., Nature 641, 932–941 (2025); [doi:10.1038/s41586-025-08757-x](https://doi.org/10.1038/s41586-025-08757-x) |

## 2. Benchmark Scenarios Overview

| Benchmark | Comparators Evaluated | Dataset / Design |
| --- | --- | --- |
| Synthetic expression simulations (`Sim1`–`Sim6`) | LOG × a, RANK × a, Scanpy `score_genes`, scDRS, Scissor, SpaPheno | 30 × 30 lattice (900 locations, 1,000 genes, 60 causal genes); 6 perturbation families × 4 levels × 10 replicates (240 signal + 240 paired null datasets) |
| Simulated GWAS | gsMap (unannotated, v1.73.8) | E16.5 mouse embryo Stereo-seq section (135,973 locations); 1000G EUR LD (N = 100,000); brain/liver/heart causal targets across 5 heritability levels + 200 pure-noise runs |
| Real tumor identity & scalability | LOG × a, RANK × a, Scanpy `score_genes`, scDRS, Scissor, SpaPheno | 10x Visium breast cancer (3,789 locations; SEDR pathology) and 10x Visium HD colorectal cancer (125,402 locations at 16 µm; SpaceHack pathology); scaling from 1,000 to 100,000 locations |
| Mouse embryogenesis (MOSTA) | gsMap (unannotated, v1.73.8) & graph-smoothed gsMap | Independent E16.5 section (135,973 locations) and 8-stage E9.5–E16.5 series (520,815 locations) across 78 human GWAS traits |
| Three-dimensional mouse brain atlas | gsMap (unannotated, v1.73.8) & 2D single-section PhenoAnchor | CCFv3-registered mouse whole-brain Stereo-seq atlas (123 coronal sections, 4.21 million cells) |

## 3. Companion Upstream & Validation Tools

| Tool | Role | Version | Usage in Study | Repository / Website | Citation & DOI |
| --- | --- | --- | --- | --- | --- |
| **MAGMA** | GWAS gene-level statistics | v1.10 | Computes gene-level association Z statistics from GWAS summary statistics for PhenoAnchor genetic anchors | [ctg.cncr.nl/software/magma](https://ctg.cncr.nl/software/magma) | de Leeuw et al., PLoS Comput. Biol. 11, e1004219 (2015); [doi:10.1371/journal.pcbi.1004219](https://doi.org/10.1371/journal.pcbi.1004219) |
| **CARD** | independent deconvolution | R package | Independent cell-type deconvolution across 53 CRC and PAAD discovery sections (7 cell compartments) | [github.com/YMa-lab/CARD](https://github.com/YMa-lab/CARD) | Ma & Zhou, Nat. Biotechnol. 40, 1349–1359 (2022); [doi:10.1038/s41587-022-01273-7](https://doi.org/10.1038/s41587-022-01273-7) |
| **cell2location** | deconvolution for SpaPheno | Python package | Estimates spatial and bulk cell-type compositions required as inputs to SpaPheno on real tissue sections | [github.com/BayraktarLab/cell2location](https://github.com/BayraktarLab/cell2location) | Kleshchevnikov et al., Nat. Biotechnol. 40, 661–671 (2022); [doi:10.1038/s41587-021-01139-4](https://doi.org/10.1038/s41587-021-01139-4) |
