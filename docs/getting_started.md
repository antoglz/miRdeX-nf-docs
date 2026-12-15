---
sidebar_position: 1
---

# Getting started

**miRdeX-nf** is a Nextflow-based pipeline for differential expression analysis of microRNAs (miRNAs) from small RNA-seq data. One of its key features is the ability to process multiple comparisons, projects, or species within a single execution. Users can provide data from all projects of interest, and miRdeX-nf will independently process each dataset and generate the corresponding results in a single pipeline run.

## Workflow overview 

![Metromap light](./img/mirdex_metromap.svg#light-mode-only)
![Metromap dark](./img/mirdex_metromap_dark.svg#dark-mode-only)


1. Optional SRA data download (`prefetch` and `fasterq-dump`)
2. Input data: SRA accessions, local FASTQ files, or precomputed count matrices
3. Read preprocessing (FASTQ):
   - Adapter and quality trimming (`fastp`)
   - Quality control (`FastQC`, `MultiQC`)
   - Filtering against user-provided reference FASTA (`Bowtie`)
   - Genome alignment with user-supplied genome (`Bowtie`)
4. Validation of sequencing depth for each library and minimum number of biological replicates per condition
5. Small RNA quantification:
   - Raw counts of small RNAs
   - Generation of raw count matrices
6. Exploratory and differential expression analysis:
   - Low-count filtering
   - Principal Component Analysis (PCA)
   - `DESeq2`
7. miRNA annotation and isomiR classification:
   - Initial alignment of sRNA sequences to reference mature and precursor miRNAs from `miRBase`, `sRNAanno`, or `PmiREN` databases (`BLASTn`)
   - Classification of aligned sequences into:
     - Canonical miRNAs (perfect match to mature sequence)
     - Templated isomiRs (sequence variants that align perfectly with the precursor)
     - Non-templated isomiRs (variants with mismatches or additions not present in the precursor)
   - Realignment of non-templated sequences to the user-provided genome to discard perfect matches elsewhere (potential false positives) (`Bowtie`)
   - Abundance filtering based on configurable minimum Reads Per Million (RPM) and relative abundance thresholds for isomiR filtering:
      - Sequences passing the filtering criteria are labeled as `PASS`
      - Sequences below the filtering thresholds are labeled as `REJECT`
   - Final classification of detected isomiRs
   - Annotation of differentially expressed sRNAs to identify those corresponding to miRNAs or isomiRs
8. Global patterns of DE miRNAs
   - Generation of binary matrices indicating which miRNAs are differentially expressed across the analyzed conditions
   - Creation of log2FC matrices showing the direction and magnitude of expression changes
   - Summary provided at both individual miRNA and miRNA family levels
   - Designed to support global analysis and identification of shared or condition-specific expression patterns

This section introduces the requirements for running **miRdeX-nf**, explains how to execute the pipeline, and provides an overview of the generated outputs.

## Prerequisites

Before running **miRdeX-nf**, you must have **Nextflow (version 26.04.0 or later)** installed, which is required to execute the workflow. Detailed installation instructions for Nextflow can be found here:

- [Nextflow installation](https://www.nextflow.io/docs/latest/getstarted.html)

In addition, you must have at least one supported execution environment installed: **Docker**, **Singularity**, or **Conda**. These environments provide the necessary containers or package management to run the pipeline reliably. Installation information for each is available at:

- [Docker installation](https://docs.docker.com/get-docker/)
- [Singularity installation](https://docs.sylabs.io/guides/3.0/user-guide/installation.html)
- [Conda installation](https://docs.conda.io/en/latest/)

## Usage

To run **miRdeX-nf**, you must provide a properly formatted samplesheet specifying the input data and metadata for each analysis. The pipeline supports multiple input types, including local FASTQ files, SRA accession lists, and precomputed count matrices. The FASTQ input format is shown below as an example; for detailed information on all supported input types and their corresponding samplesheet formats, see the [usage documentation](./usage.md).

**samplesheet.csv**:

```csv
Id,File,Metadata,Genome,Group
sample1,data/sample1.fastq.gz,metadata/PROJECT1_meta.tsv,genomes/ath.fa,
sample2,data/sample2.fastq.gz,metadata/PROJECT1_meta.tsv,genomes/ath.fa,
sample3,data/sample3.fastq.gz,metadata/PROJECT1_meta.tsv,genomes/ath.fa,
sample4,data/sample4.fastq.gz,metadata/PROJECT1_meta.tsv,genomes/ath.fa,
sample5,data/sample5.fastq.gz,metadata/PROJECT1_meta.tsv,genomes/ath.fa,
sample6,data/sample6.fastq.gz,metadata/PROJECT1_meta.tsv,genomes/ath.fa,
```

In this example, each row represents a single-end FASTQ file associated with a sample to be analyzed. The columns represent:

- **Id**: Identifier assigned to the input file. It represents the sample ID and must match the corresponding Run identifier in the metadata file.
- **File**: Path to the input FASTQ file.
- **Metadata**: Path to a metadata file describing the experimental design (e.g., sample conditions and biological replicates).
- **Genome** *(optional)*: Path to a reference genome FASTA file. Required when genome-based filtering or isomiR annotation is enabled.
- **Group** *(optional)*: Identifies the analysis group associated with a precomputed count matrix. Not required when using FASTQ files.

The pipeline can be executed directly from GitHub using Nextflow, without cloning or downloading the repository manually. To ensure reproducibility, it is recommended to specify a particular pipeline release using the `-r` option. For example, to run version `1.0.0`:

```shell
nextflow run antoglz/miRdeX-nf -r v1.0.0 \
    --input <SAMPLESHEET> \
    --outdir <OUTDIR> \
    -profile <docker/singularity/conda>
```

For further details on all pipeline features, supported input types, and configurable parameters, consult the [usage documentation](./usage.md) and [parameter documentation](./parameters.md) before running the workflow.

:::info
Make sure to select an execution profile compatible with your system (`docker`, `singularity`, or `conda`). The profile determines how dependencies and containers are managed during workflow execution.
:::

## Output

The pipeline produces a structured set of results, including processed libraries, quality control reports, quantification tables, differential expression results, and miRNA/isomiR annotations:

```plaintext
outdir/
├── 00-Data_download                  # Raw FASTQ files downloaded from SRA or provided locally
├── 01-Trimming                       # Adapter- and quality-trimmed reads after preprocessing
├── 02-QC                             # Quality control results for raw and trimmed libraries
│    ├── 01-Raw                       # QC results for unprocessed (raw) reads
│    │    ├── 01-FastQC               # Per-library FastQC reports (raw reads)
│    │    └── 02-MultiQC              # Aggregated MultiQC summary for raw reads
│    └── 02-Trimmed                   # QC results for trimmed reads
│         ├── 01-FastQC               # Per-library FastQC reports (trimmed reads)
│         └── 02-MultiQC              # Aggregated MultiQC summary for trimmed reads
├── 03-Validation                     # Analysis group validation results
├── 04-Filtering                      # Removal of unwanted sequences and non-target species reads
│    ├── 01-Database_filtering        # Reads removed by alignment to unwanted sequence databases
│    └── 02-Genome_filtering          # Reads retained/removed based on reference genome alignment
├── 05-Quantification                 # Sequence abundance estimation per library and per group
│    ├── 01-Counts_per_sample         # Raw/RPM counts for each unique sequence in each library
│    ├── 02-Counts_matrix             # Raw/RPM count matrices for each analysis group
│    └── 03-Samplesheet               # Auto-generated samplesheets to resume the workflow from precomputed counts
├── 06-DEA                            # Differential expression analysis outputs
│    ├── 01-Exploratory_analysis      # PCA, clustering, variance profiling, and outlier detection
│    └── 02-DESeq2                    # DESeq2 statistical results and diagnostic plots
├── 07-Annotation                     # miRNA/isomiR identification and annotation outputs
│    ├── 01-BLAST                     # BLASTn alignments to reference miRNA databases
│    ├── 02-miRNA_isomiR_annotation   # Preliminary per-library miRNA/isomiR annotations
│    └── 03-DEA_annotation            # Fully annotated DEA results (significant sequences)
├── 08-Global_matrices                # Global miRNA family expression matrices and mapping files
└── 09-Workflow_report                # Workflow execution reports, logs, and consolidated summaries
```

For a **comprehensive description of the generated outputs and accompanying reports**, please refer to the [output documentation](./output.md).