# Ecoli-antimicrobial-resistance-analysis
Comparative in-silico analysis of antimicrobial resistance-associated genes in ten Escherichia coli genome assemblies using CARD/RGI and QUAST

# Comparative Analysis of Antimicrobial Resistance Genes in *Escherichia coli* Genomes

## Project Overview

Antimicrobial resistance (AMR) is a major global public health concern. The increasing occurrence of antimicrobial-resistant bacteria makes it important to understand the distribution of resistance-associated genes in bacterial genomes.

This project presents a comparative in-silico analysis of antimicrobial resistance-associated genomic features in ten publicly available *Escherichia coli* genome assemblies obtained from the NCBI RefSeq database.

Genome assembly quality was assessed using QUAST, and resistance-associated genes were investigated using the Comprehensive Antibiotic Resistance Database (CARD) and Resistance Gene Identifier (RGI). The detected features were subsequently reviewed and curated to identify candidate acquired resistance determinants.

## Objectives

- Collect ten publicly available *E. coli* genome assemblies from NCBI.
- Evaluate genome assembly quality using QUAST.
- Identify AMR-associated genomic features using CARD/RGI.
- Review and classify detected resistance-associated features.
- Compare selected candidate resistance determinants across the ten genomes.
- Generate tables and visualizations to summarize the findings.

## Dataset

The study includes ten *E. coli* genome assemblies representing different strain backgrounds and pathotypes.

| Sample | Strain | NCBI RefSeq Assembly Accession |
|---|---|---|
| EC01 | K-12 MG1655 | GCF_000005845.2 |
| EC02 | O157:H7 Sakai | GCF_000008865.2 |
| EC03 | O157:H7 EDL933 | GCF_000732965.1 |
| EC04 | CFT073 | GCF_000007445.1 |
| EC05 | UTI89 | GCF_000013265.1 |
| EC06 | 55989 | GCF_000026245.1 |
| EC07 | O127:H6 E2348/69 | GCF_000026545.1 |
| EC08 | H10407 | GCF_000210475.1 |
| EC09 | O104:H4 2011C-3493 | GCF_000299455.1 |
| EC10 | O26:H11 11368 | GCF_000091005.1 |

Genome data source: [NCBI Assembly Database](https://www.ncbi.nlm.nih.gov/assembly/)

## Tools and Resources

| Tool / Resource | Application |
|---|---|
| NCBI RefSeq | Genome assembly retrieval |
| QUAST | Genome assembly quality assessment |
| CARD | Antimicrobial resistance reference database |
| RGI | Identification of AMR-associated genomic features |
| Microsoft Excel | Data organization, comparison and curation |
| GitHub | Project documentation and version control |

## Workflow

1. Selection of ten publicly available *E. coli* genome assemblies.
2. Retrieval of genome sequences and assembly metadata from NCBI.
3. Genome assembly quality assessment using QUAST.
4. Identification of AMR-associated features using CARD/RGI.
5. Organization and auditing of detected feature records.
6. Manual review and curation of candidate resistance determinants.
7. Comparative analysis of the curated candidates.
8. Preparation of tables, visualizations and the final report.

## Key Findings

- Ten *E. coli* genome assemblies were included in the comparative analysis.
- Genome assembly sizes ranged from approximately 4.64 Mb to 5.86 Mb.
- A total of 538 raw CARD/RGI hit records were reviewed.
- The audit identified 70 dataset-wide unique feature models.
- Nine candidate resistance determinants were retained in the final comparative matrix.
- EC09 had the highest number of retained candidate determinants, with seven.
- EC07 contained three retained candidates, while EC06 and EC10 each contained one.

The candidate findings represent computational predictions and require further validation.

## Repository Structure

```text
ecoli-antimicrobial-resistance-analysis/
│
├── README.md
│
├── report/
│   └── Ecoli_AMR_Project_Report.pdf
│
├── data/
│   ├── E_coli_comparative_metadata_cleaned.xlsx
│   ├── EC01-EC10_CARD_70_feature_master_audit.xlsx
│   └── EC01-EC10_curated_shortlist_analysis.xlsx
│
├── figures/
│
├── references/
│
└── LICENSE
```

## Limitations

- The analysis is based on ten selected genome assemblies and does not represent the entire diversity of *E. coli*.
- CARD/RGI outputs are computational predictions and do not independently establish phenotypic antimicrobial resistance.
- No antimicrobial susceptibility testing or experimental validation was performed.
- Some candidate gene classifications require additional sequence-level and genomic-context verification.
- Collection source, date and location were not available for all selected assemblies.
- Candidate gene counts should not be interpreted as resistance scores or clinical susceptibility results.

## Conclusion

This project demonstrates a comparative bioinformatics workflow for investigating AMR-associated genomic features in *E. coli*. The integration of genome quality assessment, CARD/RGI-based detection, feature auditing and candidate curation provides a structured approach to exploring differences among selected genome assemblies.

Further work involving sequence-context verification, phylogenetic analysis and phenotypic antimicrobial susceptibility testing would strengthen the findings.

## Author

**Project:** Comparative Analysis of Antimicrobial Resistance Genes in *Escherichia coli* Genomes

**Focus:** Bioinformatics | Microbial Genomics | Antimicrobial Resistance

