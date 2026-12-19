<h1>
  <img src="images/icon.png" align="right" height="200" alt="PhenoAnchor logo" />
  PhenoAnchor
  <br><br>
  Mapping the phenotype field in situ
</h1>

### Penghui Yang, ..., Xiang Zhou*<br clear="right">

Complex phenotypes arise from the spatial organization of cells within tissues. However, population-level genetic and clinical cohorts lack spatial resolution, leaving how phenotype associations are distributed across tissue architecture largely unknown. Here we introduce the *phenotype field*—a continuous spatial representation of phenotype-associated gene expression—and infer it directly from spatial transcriptomic data with **PhenoAnchor**. The phenotype field translates diverse genetic and clinical evidence into calibrated spatial maps across two- and three-dimensional tissues, revealing where phenotypes manifest and which genes contribute. We expect the phenotype field to provide a quantitative foundation for dissecting the spatial basis of embryonic development, disease pathogenesis and therapeutic intervention.

![Overview of PhenoAnchor](images/overview.png)

> **Repository status:** Public dataset catalogs and benchmarked method specifications are currently available below. The PhenoAnchor Python package, reproducible analysis scripts and tutorials will be released here shortly.

## Datasets & Resources

All datasets analyzed in this study are publicly available. Full inventories with sample sizes, accessions, references and download URLs are organized below:

| Resource | Scope | Readable Catalog | Machine-Readable CSV |
| --- | --- | --- | --- |
| **Spatial & tissue datasets** | 36 study-level entries: benchmark tumor sections (Visium, Visium HD), MOSTA mouse embryogenesis (8 stages + E16.5), 24 pan-cancer discovery cohorts (217 sections), 2 external validation cohorts (CRC Stereo-seq, PAAD Visium), 3 PAAD treatment cohorts (HTAN Visium, snRNA-seq, GeoMx DSP) and 5 mouse/human brain spatial atlases | [Spatial & Tissue Datasets](docs/spatial_datasets.md) | [`spatial_datasets.csv`](docs/tables/spatial_datasets.csv) |
| **Phenotype datasets & references** | TCGA PanCanAtlas RNA-seq, clinical survival & tumor purity; TabulaTIME scRNA-seq reference; gsMap genetic reference bundle; Allen CCFv3, HumanTFs, MSigDB Hallmark, Reactome, Moffitt signatures, STRING v12.0, SynGO 1.3 and Open Targets 26.09 | [Phenotype Datasets & References](docs/phenotype_datasets.md) | [`phenotype_references.csv`](docs/tables/phenotype_references.csv) |
| **Human GWAS summary statistics** | All 100 complex traits across 51 studies (34 brain, 52 body, 14 null-like; 78 mapped across MOSTA embryogenesis, all 100 mapped onto 3D brain atlases) | [GWAS Catalog (100 traits)](docs/phenotype_datasets.md#4-human-gwas-summary-statistics-100-traits-51-studies) | [`gwas_traits.csv`](docs/tables/gwas_traits.csv) |
| **Rare-variant exome burden** | All 25 rare coding variant traits across 6 portals (SCHEMA v2, Autism Genomics Browser, BipEx v2, Epi25, IBD Exome Browser, Genebass; 8 brain, 17 body) | [Rare-Variant Catalog (25 traits)](docs/phenotype_datasets.md#3-rare-variant-exome-burden-traits-25-traits-6-studies--portals) | [`rare_variant_traits.csv`](docs/tables/rare_variant_traits.csv) |

## Compared Methods

PhenoAnchor was benchmarked against seven methods spanning gene-set scoring, bulk-to-spatial projection and genetic spatial mapping, alongside three companion upstream/validation tools. Detailed inputs, score definitions, call rules, versions, software repositories and citations are documented in [Compared Methods & Companion Tools](docs/compared_methods.md) ([`compared_methods.csv`](docs/tables/compared_methods.csv)).

| Method | Category | Version | Repository / Reference |
| --- | --- | --- | --- |
| **LOG × a** / **RANK × a** | Gene scoring (baselines) | Baseline | [Foroutan et al., *BMC Bioinformatics* (2018)](https://doi.org/10.1186/s12859-018-2435-4) |
| **Scanpy `score_genes`** | Gene scoring | v1.11.5 | [scverse/scanpy](https://github.com/scverse/scanpy) · [Wolf et al., *Genome Biol.* (2018)](https://doi.org/10.1186/s13059-017-1382-0) |
| **scDRS** | Gene scoring | v1.0.2 | [martinjzhang/scDRS](https://github.com/martinjzhang/scDRS) · [Zhang et al., *Nat. Genet.* (2022)](https://doi.org/10.1038/s41588-022-01167-z) |
| **Scissor** | Bulk projection | Seurat v4.4.0 | [sunduanchen/Scissor](https://github.com/sunduanchen/Scissor) · [Sun et al., *Nat. Biotechnol.* (2022)](https://doi.org/10.1038/s41587-021-01091-3) |
| **SpaPheno** | Bulk projection | 2026 release | [Duan-Lab1/SpaPheno](https://github.com/Duan-Lab1/SpaPheno) · [Duan et al., *Genome Med.* (2026)](https://doi.org/10.1186/s13073-026-01645-7) |
| **gsMap** | Genetic spatial mapping | v1.73.8 | [JianYang-Lab/gsMap](https://github.com/JianYang-Lab/gsMap) · [Song et al., *Nature* (2025)](https://doi.org/10.1038/s41586-025-08757-x) |

## About
Should you have any questions, please feel free to contact the author of the manuscript, Dr. Penghui Yang (penghui.yang@yale.edu).
