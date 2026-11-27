# ngs-DMSO-HHT-comparison

## Paper

Ye C, Ho DJ, Neri M, Yang C et al. DRUG-seq for miniaturized high-throughput transcriptome profiling in drug discovery. Nat Commun 2018 Oct 17;9(1):4307. PMID: 3033348

https://pmc.ncbi.nlm.nih.gov/articles/PMC6192987/

##
De Loera Chávez Gerardo Hernán & González Santoyo Mauricio

# Transcriptomic Profiling & Mechanism of Action Analysis of Homoharringtonine via DRUG-seq

An end-to-end R-based transcriptomic analysis workflow evaluating the transcriptional response to **Homoharringtonine** versus **DMSO** vehicle control using miniaturized, high-throughput **DRUG-seq** data.

---

## Biological Context and Motivation

High-throughput drug discovery requires scalable transcriptomic platforms capable of profiling thousands of chemical perturbations without the prohibitive library preparation costs of conventional bulk RNA-seq. 

This project analyzes data from **Ye et al. (*Nature Communications*, 2018)**, which introduced **Digital RNA with pertUrbation of Genes (DRUG-seq)**—a cost-effective, miniaturized RNA-seq platform designed to capture genome-wide expression dynamics and cluster compounds by their **Mechanism of Action (MoA)** despite lower per-sample sequencing depth.

### Study Objective
To build a reproducible, structured bioinformatics pipeline that replicates and validates biological insights from the original study by:
1. Assessing data quality and library depth characteristics specific to miniaturized DRUG-seq counts.
2. Identifying Differentially Expressed Genes (**DEGs**) between **Homoharringtonine** (a translation elongation inhibitor) and **DMSO** controls.
3. Interpreting downstream pathway perturbations through **Functional Enrichment** and **Gene Set Analysis (GSA)** to verify MoA recovery.

---

## Analytical Workflow

```text
Raw Count Matrix & Metadata (SummarizedExperiment)
       │
       ▼
1. Exploratory Data Analysis & QC (Library sizes, zero-inflation, PCA/MDS)
       │
       ▼
2. Filtering & Normalization (Low-expression filtering, TMM normalization)
       │
       ▼
3. Differential Expression Modeling (edgeR GLM / dispersion estimation)
       │
       ▼
4. Functional Enrichment & Gene Set Analysis (GO / KEGG / Hallmark pathways)
       │
       ▼
5. Biological Interpretation & MoA Validation vs. Ye et al. (2018)
