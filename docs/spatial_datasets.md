# Spatial & Tissue Datasets

Complete inventory of all public spatial transcriptomic datasets, pathology annotations, single-nucleus RNA-seq and GeoMx DSP cohorts analyzed in **PhenoAnchor** (36 study-level entries).

> Machine-readable CSV: [`docs/tables/spatial_datasets.csv`](tables/spatial_datasets.csv)

## 1. Benchmark Tumor Sections & Pathology Annotations

Real-tissue tumor identity and scalability benchmarks.

| Study / Dataset | Species | Platform / Modality | Sample Size | Figures | Source / Accession | Reference / URL |
| --- | --- | --- | --- | --- | --- | --- |
| 10x Genomics human breast cancer (Block A, Sections 1 & 2) | Human | 10x Visium (55 µm) | 2 sections (Section 1: 3,789 locations; Section 2: 3,984 locations) | Fig. 3; Sup. Figs. S4, S13 | 10x Genomics (V1_Breast_Cancer_Block_A_Section_1/2) | [www.10xgenomics.com/datasets/human-breast-can...](https://www.10xgenomics.com/datasets/human-breast-cancer-block-a-section-1-1-standard-1-0-0); [www.10xgenomics.com/datasets/human-breast-can...](https://www.10xgenomics.com/datasets/human-breast-cancer-block-a-section-2-1-standard-1-0-0) |
| SEDR breast cancer Visium pathology annotation | Human | H&E manual annotation | 3,789 locations (4 classes: IDC, CIS, TE, H) | Sup. Fig. S4 | GitHub JinmiaoChenLab/SEDR_analyses | Xu et al., Genome Med. 16, 12 (2024); [doi:10.1186/s13073-024-01283-x](https://doi.org/10.1186/s13073-024-01283-x) |
| 10x Genomics human colorectal cancer Visium HD (FFPE) | Human | 10x Visium HD (16 µm) | 1 section (125,402 QC locations; 125,292 annotated) | Sup. Figs. S5, S6 | 10x Genomics; NCBI GEO GSE280318 | de Oliveira et al., Nat. Genet. 57, 1512–1523 (2025); [doi:10.1038/s41588-025-02193-3](https://doi.org/10.1038/s41588-025-02193-3) |
| SpaceHack colorectal cancer Visium HD pathology annotation | Human | H&E manual annotation (16 µm) | 131,228 locations (6 classes: Neoplasm vs non-neoplastic) | Sup. Figs. S5, S6 | Zenodo 11077886 | Sun et al., Nat. Methods 23, 1814–1826 (2026); [doi.org/10.5281/zenodo.11077886](https://doi.org/10.5281/zenodo.11077886) |

## 2. Mouse Embryogenesis Atlas (MOSTA)

Eight developmental stages (E9.5–E16.5; 520,815 locations) and an independent E16.5 whole-embryo benchmark section (135,973 locations).

| Study / Dataset | Species | Platform / Modality | Sample Size | Figures | Source / Accession | Reference / URL |
| --- | --- | --- | --- | --- | --- | --- |
| MOSTA mouse organogenesis Stereo-seq atlas (E9.5–E16.5 & E16.5_E1S4) | Mouse | Stereo-seq (Bin50, ~25 µm) | 8-stage series: 520,815 locations (45 annotations); E16.5 benchmark: 135,973 locations (20 annotations) | Fig. 2; ED Fig. 2; Sup. Figs. S3, S7–S12 | CNGB STOmicsDB STDS0000058 | Chen et al., Cell 185, 1777–1792 (2022); [doi:10.1016/j.cell.2022.04.003](https://doi.org/10.1016/j.cell.2022.04.003) |

## 3. Pan-Cancer Spatial Discovery Cohorts

217 spatial transcriptomic sections from 24 cohorts across seven epithelial cancers (20 studies below plus 10x Genomics Block A Sections 1 & 2 above).

| Study / Dataset | Species | Platform / Modality | Sample Size | Figures | Source / Accession | Reference / URL |
| --- | --- | --- | --- | --- | --- | --- |
| Bassiouni et al. (2023) — TNBC spatial cohort | Human | 10x Visium | BRCA: 43 sections (22 patients, 56,567 locations) | Fig. 3; Sup. Fig. S13 | NCBI GEO GSE210616 | Bassiouni et al., Cancer Res. 83, 34–48 (2023); [doi:10.1158/0008-5472.CAN-22-2682](https://doi.org/10.1158/0008-5472.CAN-22-2682) |
| Andersson et al. (2021) — HER2ST breast cancer cohort | Human | Legacy Spatial Transcriptomics | BRCA: 30 sections (7 patients, 12,534 locations) | Fig. 3; Sup. Fig. S13 | Zenodo 4751624 | Andersson et al., Nat. Commun. 12, 6012 (2021); [doi:10.1038/s41467-021-26271-2](https://doi.org/10.1038/s41467-021-26271-2) |
| Perelmuter et al. (2024) — Breast cancer cohort | Human | 10x Visium | BRCA: 16 sections (16 patients, 41,376 locations) | Fig. 3; Sup. Fig. S13 | NCBI GEO GSE242311 | Perelmuter et al., Int. J. Mol. Sci. 25, 11109 (2024); [doi:10.3390/ijms252011109](https://doi.org/10.3390/ijms252011109) |
| Coutant et al. (2023) — TNBC spatial cohort | Human | 10x Visium | BRCA: 11 sections (21,813 locations) | Fig. 3; ED Fig. 3; Sup. Fig. S13 | NCBI GEO GSE213688 | Coutant et al., Lab. Invest. 103, 100258 (2023); [doi:10.1016/j.labinv.2023.100258](https://doi.org/10.1016/j.labinv.2023.100258) |
| Wu et al. (2021) — Breast cancer atlas | Human | 10x Visium | BRCA: 6 sections (6 patients, 15,611 locations) | Fig. 3; Sup. Fig. S13 | Zenodo 4739739 | Wu et al., Nat. Genet. 53, 1334–1347 (2021); [doi:10.1038/s41588-021-00911-1](https://doi.org/10.1038/s41588-021-00911-1) |
| Barkley et al. (2022) — Multi-cancer spatial cohort | Human | 10x Visium | 6 sections (3 BRCA, 2 OV, 1 PAAD; 11,805 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE203612 | Barkley et al., Nat. Genet. 54, 1192–1201 (2022); [doi:10.1038/s41588-022-01141-9](https://doi.org/10.1038/s41588-022-01141-9) |
| 10x Genomics public BRCA & CRC Visium cohorts | Human | 10x Visium / CytAssist | 7 sections (3 BRCA, 4 CRC; 36,495 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | 10x Genomics Public Datasets (incl. CG000709) | [www.10xgenomics.com/datasets](https://www.10xgenomics.com/datasets) |
| Valdeolivas et al. (2024) — Colorectal cancer cohort | Human | 10x Visium | CRC: 14 sections (7 patients, 20,733 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | Zenodo 7760264 | Valdeolivas et al., npj Precis. Oncol. 8, 10 (2024); [doi:10.1038/s41698-023-00488-4](https://doi.org/10.1038/s41698-023-00488-4) |
| Wang et al. (2023) — Colorectal cancer cohort | Human | 10x Visium | CRC: 6 sections (22,260 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE225857 | Wang et al., Sci. Adv. 9, eadf5464 (2023); [doi:10.1126/sciadv.adf5464](https://doi.org/10.1126/sciadv.adf5464) |
| Park et al. (2024) — Colorectal cancer cohort | Human | 10x Visium | CRC: 4 sections (16,096 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE226997 | Park et al., Cell Rep. 43, 113912 (2024); [doi:10.1016/j.celrep.2024.113912](https://doi.org/10.1016/j.celrep.2024.113912) |
| Tanjak et al. (2024) — Colorectal cancer cohort | Human | 10x Visium | CRC: 4 sections (2 patients, 19,967 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE267401 | Tanjak et al., Clin. Exp. Med. 25, 2 (2024); [doi:10.1007/s10238-024-01515-9](https://doi.org/10.1007/s10238-024-01515-9) |
| Qi et al. (2022) — Colorectal cancer cohort | Human | 10x Visium | CRC: 4 sections (4 patients, 14,252 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | Mendeley Data ys6j8bndby v2 (HRA000979) | Qi et al., Nat. Commun. 13, 1742 (2022); [doi:10.1038/s41467-022-29366-6](https://doi.org/10.1038/s41467-022-29366-6) |
| Cheng et al. (2022) — Head and neck cancer cohort | Human | 10x Visium | HNSC: 8 sections (12,038 locations) | Fig. 3; Sup. Fig. S13 | NCBI GEO GSE181300 | Cheng et al., J. Immunother. Cancer 10, e004832 (2022); [doi:10.1136/jitc-2022-004832](https://doi.org/10.1136/jitc-2022-004832) |
| Meylan et al. (2022) — Clear-cell renal carcinoma cohort | Human | 10x Visium | KIRC: 24 sections (24 patients, 74,220 locations) | Fig. 3; ED Fig. 3; Sup. Fig. S13 | NCBI GEO GSE175540 | Meylan et al., Immunity 55, 527–541 (2022); [doi:10.1016/j.immuni.2022.02.001](https://doi.org/10.1016/j.immuni.2022.02.001) |
| Davidson et al. (2023) — Clear-cell renal carcinoma cohort | Human | 10x Visium | KIRC: 2 sections (7,079 locations) | Fig. 3; Sup. Fig. S13 | NCBI GEO GSE210041 | Davidson et al., Cancer Res. 83, 2952–2969 (2023); [doi:10.1158/0008-5472.CAN-22-3034](https://doi.org/10.1158/0008-5472.CAN-22-3034) |
| Zhu et al. (2022) — Lung adenocarcinoma cohort | Human | 10x Visium | LUAD: 6 sections (17,598 locations) | Fig. 3; Sup. Fig. S13 | NCBI GEO GSE189487 | Zhu et al., Exp. Mol. Med. 54, 2060–2076 (2022); [doi:10.1038/s12276-022-00896-9](https://doi.org/10.1038/s12276-022-00896-9) |
| Denisenko et al. (2024) — High-grade serous ovarian cancer cohort | Human | 10x Visium | OV: 8 sections (20,123 locations) | Fig. 3; Sup. Fig. S13 | NCBI GEO GSE211956 | Denisenko et al., Nat. Commun. 15, 2860 (2024); [doi:10.1038/s41467-024-47271-y](https://doi.org/10.1038/s41467-024-47271-y) |
| Moncada et al. (2020) — Pancreatic ductal adenocarcinoma cohort | Human | Legacy Spatial Transcriptomics | PAAD: 10 sections (3,285 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE111672 | Moncada et al., Nat. Biotechnol. 38, 333–342 (2020); [doi:10.1038/s41587-019-0392-8](https://doi.org/10.1038/s41587-019-0392-8) |
| Lyubetskaya et al. (2022) — Pancreatic ductal adenocarcinoma cohort | Human | 10x Visium | PAAD: 3 sections (7,697 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE211895 | Lyubetskaya et al., Cell Rep. Methods 2, 100340 (2022); [doi:10.1016/j.crmeth.2022.100340](https://doi.org/10.1016/j.crmeth.2022.100340) |
| Sans et al. (2023) — Pancreatic ductal adenocarcinoma cohort | Human | 10x Visium | PAAD: 3 sections (3,559 locations) | Fig. 3; ED Fig. 3; Sup. Figs. S13, S14 | NCBI GEO GSE233293 | Sans et al., Cancer Discov. 13, 1844–1861 (2023); [doi:10.1158/2159-8290.CD-22-1200](https://doi.org/10.1158/2159-8290.CD-22-1200) |

## 4. External Pan-Cancer Validation Cohorts

Two independent cross-platform validation cohorts: treatment-naive CRC Stereo-seq (`STT0000036`) and primary tumor Visium sections from metastatic PDAC (`GSE274557`).

| Study / Dataset | Species | Platform / Modality | Sample Size | Figures | Source / Accession | Reference / URL |
| --- | --- | --- | --- | --- | --- | --- |
| Feng et al. (2024) — External CRC Stereo-seq cohort | Human | Stereo-seq (50 µm) | 10 treatment-naive sections (9 patients, 127,073 locations; 8 fibroblast & 3 macrophage states) | Fig. 3; ED Fig. 3; Sup. Fig. S15 | CNGB STOmicsDB STT0000036 | Feng et al., Nat. Commun. 15, 10259 (2024); [doi:10.1038/s41467-024-54710-3](https://doi.org/10.1038/s41467-024-54710-3) |
| Pei et al. (2025) — External PAAD Visium cohort | Human | 10x Visium (100 µm pitch) | 19 primary tumor sections (13 patients with metastatic PDAC, 45,612 locations) | Fig. 3; Sup. Fig. S15 | NCBI GEO GSE274557 | Pei et al., Nature 642, 212–221 (2025); [doi:10.1038/s41586-025-08927-x](https://doi.org/10.1038/s41586-025-08927-x) |

## 5. Pancreatic Cancer (PAAD) Treatment Cohorts

Three independent multimodal PAAD treatment cohorts spanning Visium spatial sections (HTAN), malignant single-nucleus RNA-seq (`GSE202051`) and longitudinal GeoMx DSP biopsies (`GSE313748`).

| Study / Dataset | Species | Platform / Modality | Sample Size | Figures | Source / Accession | Reference / URL |
| --- | --- | --- | --- | --- | --- | --- |
| HTAN WUSTL (HTA12) — PAAD treatment Visium cohort | Human | 10x Visium | 18 primary sections, 14 donors (6 untreated, 8 treated; 62,190 locations) | Fig. 4; ED Fig. 4; Sup. Figs. S16, S18 | HTAN WUSTL (HTA12; dbGaP phs002371) | Cui Zhou et al., Nat. Genet. 54, 1390 (2022); Mo et al., Nature 634, 1178 (2024) |
| Hwang et al. (2022) — PAAD neoadjuvant snRNA-seq cohort | Human | 10x Chromium snRNA-seq | 64,507 malignant nuclei across 38 patients (18 untreated, 20 treated) | Fig. 4; ED Fig. 4; Sup. Fig. S16 | NCBI GEO GSE202051 | Hwang et al., Nat. Genet. 54, 1178–1191 (2022); [doi:10.1038/s41588-022-01134-8](https://doi.org/10.1038/s41588-022-01134-8) |
| Perez et al. (2026) — Metastatic PAAD longitudinal GeoMx cohort | Human | NanoString GeoMx DSP WTA | 679 regions across 34 patients (14 paired pre-/on-treatment; center, Ring 1, Ring 2) | Fig. 4; Sup. Figs. S16, S19 | NCBI GEO GSE313748 | Perez et al., Nat. Cancer 7, 928–943 (2026); [doi:10.1038/s43018-026-01165-8](https://doi.org/10.1038/s43018-026-01165-8) |

## 6. Three-Dimensional Mouse & Human Brain Atlases

Three CCFv3-registered whole-brain 3D mouse atlases (Stereo-seq, Slide-seq, MERFISH), the Allen CCFv3 ontology/mesh, and two human brain spatial datasets (DLPFC Visium, hippocampal CosMx).

| Study / Dataset | Species | Platform / Modality | Sample Size | Figures | Source / Accession | Reference / URL |
| --- | --- | --- | --- | --- | --- | --- |
| Han et al. (2025) — Mouse whole-brain 3D Stereo-seq atlas (Mouse1) | Mouse | Stereo-seq V2 + Allen CCFv3 | 123 coronal sections, 4,209,603 cells, 29,006 genes, 442 areas (≥150 cells) | Fig. 5; ED Figs. 5, 8–10; Sup. Fig. S20 | BSDC 1888062851995131906 v2 | Han et al., Neuron 113, 2141–2160 (2025); [doi:10.1016/j.neuron.2025.02.015](https://doi.org/10.1016/j.neuron.2025.02.015) |
| Langlieb et al. (2023) — Mouse whole-brain 3D Slide-seq atlas | Mouse | Slide-seqV2 (50 µm) + CCFv3 | 101 coronal pucks, 433,347 locations, 415 areas (≥150 locations) | Fig. 5; ED Figs. 5, 6; Sup. Fig. S20 | BrainCellData Portal | Langlieb et al., Nature 624, 333–342 (2023); [doi:10.1038/s41586-023-06818-7](https://doi.org/10.1038/s41586-023-06818-7) |
| Zhang et al. (2023) — Mouse whole-brain 3D MERFISH atlas | Mouse | MERFISH (1,120 genes) + CCFv3 | 129 coronal sections, 3,816,293 cells, 636 areas (≥150 cells) | Fig. 5; ED Figs. 5, 6; Sup. Fig. S20 | CZ CELLxGENE Discover (0cca8620-8dee-45d0-aef5-23f032a5cf09) | Zhang et al., Nature 624, 343–354 (2023); [doi:10.1038/s41586-023-06808-9](https://doi.org/10.1038/s41586-023-06808-9) |
| Allen Mouse Brain CCFv3 ontology & 3D surface mesh | Mouse | Allen CCF 2020 / 2017 mesh | 688 parcellation terms; whole-brain root mesh (997.obj) | Fig. 5; ED Figs. 5, 6, 8 | Allen Institute Informatics Archive | Wang et al., Cell 181, 936–953 (2020); [doi:10.1016/j.cell.2020.04.007](https://doi.org/10.1016/j.cell.2020.04.007) |
| Maynard et al. (2021) — Human DLPFC Visium dataset | Human | 10x Visium + manual layers | 10 sections from 3 donors (38,846 locations, L1–L6 & WM) | Fig. 5; ED Figs. 5, 7; Sup. Fig. S20 | spatialLIBD / HumanPilot | Maynard et al., Nat. Neurosci. 24, 425–436 (2021); [doi:10.1038/s41593-020-00787-0](https://doi.org/10.1038/s41593-020-00787-0) |
| Bruker CosMx human hippocampus whole-transcriptome dataset | Human | CosMx SMI WTx (18,935 genes) | 1 FFPE section (S0; 131,088 QC cells) | Fig. 5; ED Figs. 5, 7; Sup. Fig. S20 | Bruker Spatial Biology Public WTx | He et al., Nat. Biotechnol. 40, 1794 (2022); Khafizov et al., bioRxiv (2024) |
