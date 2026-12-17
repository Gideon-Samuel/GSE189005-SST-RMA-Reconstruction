# GSE189005: Independent SST-RMA Reconstruction and Validation

An independent reconstruction of gene-level expression profiles from the raw CEL files of **GSE189005**, using the SST-RMA normalization workflow, followed by validation against the submitter-provided CHP data.

## Project Overview

Microarray expression data are often distributed in both raw and processed formats. Independent reconstruction of processed expression profiles provides an opportunity to assess reproducibility and establish a transparent computational workflow for downstream analysis.

This project focuses on the independent reconstruction of gene-level expression profiles from the raw CEL files of GSE189005 and the evaluation of their consistency with the original submitter-provided data.

## Problem

Although GSE189005 provides raw CEL files and submitter-generated CHP files, independently reproducing the gene-level expression profiles requires performing the preprocessing workflow and verifying the reconstructed values against the original data.

## Solution

Gene-level expression profiles were independently reconstructed from the raw CEL files using the **Signal Space Transformation Robust Multi-array Average (SST-RMA)** workflow in Thermo Fisher Transcriptome Analysis Console (TAC).

The reconstructed profiles were compared with the submitter-provided CHP data to evaluate expression-level concordance and sample-level consistency.

The resulting full-precision expression matrix provides a reconstructed resource for downstream gene-expression analysis.

## Reconstruction and Validation

The reconstruction and validation workflow consisted of the following steps:

1. **Data acquisition:** Raw CEL files associated with GSE189005 were obtained from the Gene Expression Omnibus (GEO).
2. **Expression reconstruction:** SST-RMA preprocessing was performed using Thermo Fisher TAC.
3. **Expression extraction:** Reconstructed expression values were extracted from the generated CHP files.
4. **Validation:** Reconstructed expression profiles were compared against the submitter-provided CHP data.
5. **Matrix generation:** A full-precision gene-level expression matrix was constructed and exported for downstream analysis.

## PCA: Original vs Reconstructed Expression Profiles

Principal component analysis (PCA) was performed to compare the original and reconstructed expression profiles in a shared principal-component space.

Each point represents a sample, with different shapes distinguishing the original and reconstructed datasets. The overlap between corresponding samples indicates that the reconstruction preserves the overall sample-level expression structure.

![PCA comparison of original and reconstructed expression profiles](results/figures/02_PCA_comparison.png)

## Expression-Level Concordance

Expression-level concordance was evaluated by comparing the original and reconstructed expression values across their shared features and samples.

This comparison provides a direct assessment of how closely the independently reconstructed expression values reproduce those in the submitter-provided CHP files.

The corresponding visualization and detailed validation outputs are available in the `results/` directory.

## Intended Use

The reconstructed expression matrix can serve as a starting point for downstream gene-expression analyses, including:

- Exploratory data analysis.
- Differential gene-expression analysis.
- Functional enrichment and pathway analysis.
- Further biological interpretation.

Appropriate feature annotation and consideration of the original experimental design are required before downstream analysis.

## Repository Structure

```text
GSE189005-SST-RMA-Reconstruction/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── codes/
│   └── reconstruct_validate_GSE189005.Rmd
│
└── results/
    ├── figures/
    │   ├── 01_expression_concordance.png
    │   ├── 01_expression_concordance.pdf
    │   ├── 02_PCA_comparison.png
    │   └── 02_PCA_comparison.pdf
    │
    ├── validation/
    │   ├── validation_45_samples.csv
    │   └── validation_summary.csv
    │
    ├── sample_mapping.csv
    ├── chp_metadata_reconstructed.csv
    ├── final_dataset_summary.csv
    └── sessionInfo.txt
```

## Reproducibility

The R Markdown workflow used for reconstruction and validation is available in the `codes/` directory.

Software versions and session information are provided in `results/sessionInfo.txt`.

## Data Source

**Gene Expression Omnibus (GEO):** [GSE189005](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE189005)

Raw CEL files and submitter-provided CHP files originate from the GSE189005 dataset. These files are not redistributed in this repository.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
