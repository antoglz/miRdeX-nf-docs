---
sidebar_position: 3
---

# Parameters

## <FAIcon icon="fa-solid fa-terminal" className="fa-1x" /> Input/output options

Define where the pipeline should find input data and save output data.

<div class="table-container">
  <table class="base-table param-table">
    <thead>
      <tr>
        <th>Parameter</th>
        <th>Description</th>
        <th>Info</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <FAIcon icon="fa-solid fa-terminal" />&nbsp;<code>--input</code>
        </td>
        <td>Path to comma-separated file containing information about the samples in the experiment.</td>
        <td>
          <span class="badge required">Required</span>
          <div><strong>Type:</strong> <code>string</code></div>
          <div><strong>Pattern:</strong> <code>^\S+\.csv$</code></div>
        </td>
      </tr>
      <tr>
        <td>
          <FAIcon icon="fa-solid fa-folder-open" />&nbsp;<code>--outdir</code>
        </td>
        <td>Directory where the results will be saved (absolute paths recommended).</td>
        <td>
          <span class="badge required">Required</span>
          <div><strong>Type:</strong> <code>string</code></div>
          <div><strong>Format:</strong> Directory path</div>
        </td>
      </tr>
      <tr>
        <td>
          <FAIcon icon="fa-solid fa-envelope" />&nbsp;<code>--email</code>
        </td>
        <td>Email address for completion summary.</td>
        <td>
          <div><strong>Type:</strong> <code>string</code></div>
          <div class="scroll-row"><strong>Pattern:</strong> <code>^([a-zA-Z0-9_\-\.]+)@([a-zA-Z0-9_\-\.]+)\.([a-zA-Z]{2,5})$</code></div>
        </td>
      </tr>
    </tbody>
  </table>
</div>

## <FAIcon icon="fa-solid fa-gear" className="fa-1x" /> Execution mode options

Options that define the starting point and scope of the pipeline execution. These options allow partial execution or resumption from intermediate steps.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-scissors" />&nbsp;<code>--only_preprocessing</code></div>
      </td>
      <td>Runs only the preprocessing steps — including trimming, validation, and FastQC/MultiQC. Skips quantification, differential expression analysis (DEA), and miRNA annotation.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-scissors" />&nbsp;<code>--only_preprocessing_and_counts</code></div>
      </td>
      <td>
        Runs preprocessing and quantification steps to generate count matrices, skipping differential expression analysis (DEA) and miRNA annotation.
      </td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-table" />&nbsp;<code>--from_counts</code>
      </td>
      <td>Indicates that the input samplesheet provides paths to raw count tables instead of sequencing libraries. The pipeline skips preprocessing and quantification, starting directly from the DEA step using these tables.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
  </tbody>
</table>



## <FAIcon icon="fa-solid fa-search" className="fa-1x" /> FastQC/MultiQC options

Options to customize FastQC and MultiQC behavior.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-plus" />&nbsp;<code>--extra_fastqc_args</code></div>
      </td>
      <td>Extra options to customize FastQC execution.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-plus" />&nbsp;<code>--extra_multiqc_args</code></div>
      </td>
      <td>Extra options to customize MultiQC report generation.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
  </tbody>
</table>


## <FAIcon icon="fa-solid fa-scissors" className="fa-1x" /> Trimming options

Options to adjust read trimming criteria.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-dna" />&nbsp;<code>--trimming_adapters</code></div>
      </td>
      <td>FASTA file with the adapters that must be removed during the trimming process.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-ruler" />&nbsp;<code>--trimming_min_len</code>
      </td>
      <td>Minimum read length.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>20</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-ruler" />&nbsp;<code>--trimming_max_len</code>
      </td>
      <td>Maximum read length.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>25</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div><FAIcon icon="fa-solid fa-plus" />&nbsp;<code>--trimming_custom_args</code></div>
      </td>
      <td>User-defined extra parameters to customize fastp behavior during read trimming.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
  </tbody>
</table>


## <FAIcon icon="fa-solid fa-check" className="fa-1x" /> Validation options

Options to define criteria for validating sequencing libraries and experimental comparisons.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-align-left" />&nbsp;<code>--validation_depth</code>
      </td>
      <td>Minimum read depth required for a sequencing library to be considered valid.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>500000</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-copy" />&nbsp;<code>--validation_rep</code>
      </td>
      <td>Minimum number of biological replicates needed to validate a comparison (e.g., control vs treated).</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>2</code></div>
      </td>
    </tr>
  </tbody>
</table>

## <FAIcon icon="fa-solid fa-filter" className="fa-1x" /> Filtering options

Options to configure filtering of sequencing reads based on database or genome alignment criteria.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-database" />&nbsp;<code>--filt_db</code>
      </td>
      <td>Path to the FASTA file used to remove sequences from the libraries. Database-based filtering is only performed if this file is provided.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-dna" />&nbsp;<code>--filt_genome</code>
      </td>
      <td>Indicates whether reads should be aligned to the species genome to retain only matching sequences.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-plus" />&nbsp;<code>--bowtie_filt_db_ext_args</code></div>
      </td>
      <td>Additional parameters to pass to Bowtie for database filtering.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-plus" />&nbsp;<code>--bowtie_filt_genome_ext_args</code></div>
      </td>
      <td>Additional parameters to pass to Bowtie for genome filtering.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
  </tbody>
</table>

## <FAIcon icon="fa-solid fa-table" className="fa-1x" /> Quantification options

Parameters related to the quantification of sequencing reads and filtering based on count thresholds.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-angle-down" />&nbsp;<code>--min_counts</code>
      </td>
      <td>Minimum number of counts required for a sequence to be considered.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>5</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-copy" />&nbsp;<code>--min_samples</code>
      </td>
      <td>Minimum number of samples in which the sequence must meet the <code>--min_counts</code> threshold to avoid being filtered out.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>3</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-sd-card" />&nbsp;<code>--counts_not_memory</code></div>
      </td>
      <td>Indicates whether the SQLite database used to generate the count matrices should not be loaded into memory. This can reduce memory consumption at the cost of performance.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-table" />&nbsp;<code>--calculate_rpm</code>
      </td>
      <td>Calculate normalized Reads Per Million (RPM) count tables in addition to raw counts.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
  </tbody>
</table>


## <FAIcon icon="fa-solid fa-chart-simple" className="fa-1x" /> Differential expression analysis options

Options related to exploratory analysis (EA) and subsequent differential expression analysis (DEA).

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-less-than-equal" />&nbsp;<code>--ea_p_value</code>
      </td>
      <td>P-value threshold for Mann–Whitney–Wilcoxon tests used to assess whether sample groups are spatially separated in PCA.</td>
      <td>
        <div><strong>Type:</strong> <code>number</code></div>
        <div><strong>Default:</strong> <code>0.05</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-less-than-equal" />&nbsp;<code>--dea_alpha</code>
      </td>
      <td>Significance level (alpha) used for determining statistical significance in DEA.</td>
      <td>
        <div><strong>Type:</strong> <code>number</code></div>
        <div><strong>Default:</strong> <code>0.05</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-greater-than-equal" />&nbsp;<code>--log2fc_threshold</code>
      </td>
      <td>A non-negative value that specifies a log2FC threshold.</td>
      <td>
        <div><strong>Type:</strong> <code>number</code></div>
        <div><strong>Default:</strong> <code>0</code></div>
      </td>
    </tr>
  </tbody>
</table>

## <FAIcon icon="fa-solid fa-magnifying-glass" className="fa-1x" /> miRNA/isomiR annotation options

Options for miRNA annotation of differentially expressed sequences through curated databases and specific sequence-matching criteria.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-database" />&nbsp;<code>--databases</code>
      </td>
      <td>Comma-separated string indicating the databases to use for miRNA identification and their order of preference. The search proceeds sequentially through the listed databases until the species is found. Allowed databases are miRBase, sRNAanno, and/or PmiREN.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
        <div class="scroll-row"><strong>Default:</strong> <code>mirbase,pmiren,srnaanno</code></div>
        <div class="scroll-row"><strong>Pattern:</strong> <code>^[A-Za-z0-9_]+(,[A-Za-z0-9_]+)*$</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-database" />&nbsp;<code>--databases_mode</code>
      </td>
      <td>Mode used to obtain the reference databases. <code>stable</code> uses pre-harmonized reference databases downloaded from Zenodo, whereas <code>latest</code> retrieves and harmonizes the original databases.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
        <div><strong>Default:</strong> <code>stable</code></div>
        <div><strong>Allowed values:</strong> <code>stable</code>, <code>latest</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-code-branch" />&nbsp;<code>--databases_set_version</code>
      </td>
      <td>Version of the stable reference database dataset to use. This parameter is only relevant when <code>--databases_mode</code> is set to <code>stable</code>.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code> or <code>number</code></div>
        <div><strong>Default:</strong> <code>1.0</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-list-ul" />&nbsp;<code>--mirna_classes</code>
      </td>
      <td>Comma-separated string specifying which miRNA classes or variants will be considered during the annotation process.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
        <div class="scroll-row"><strong>Default:</strong> <code>ref_miRNA,iso_5p,iso_3p,iso_add3p,iso_add5p,iso_snv_seed,iso_snv_central_offset,iso_snv_central,iso_snv_central_supp,iso_snv,Mixed,Mixed_shift,Undefined</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-arrows-rotate" />&nbsp;<code>--substitutions</code>
      </td>
      <td>Maximum number of allowed internal substitutions (not at sequence ends).</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>1</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-backward-step" />&nbsp;<code>--five_add</code>
      </td>
      <td>Maximum number of non-templated nucleotides allowed at the 5′ end.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>0</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward-step" />&nbsp;<code>--three_add</code>
      </td>
      <td>Maximum number of non-templated nucleotides allowed at the 3′ end.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>3</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward-step" />&nbsp;<code>--ends_modification</code>
      </td>
      <td>Maximum total allowed modifications (substitutions) across both ends (5′ + 3′).</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>4</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-plus" />&nbsp;<code>--bowtie_nti_ext_args</code></div>
      </td>
      <td>Additional parameters to pass to Bowtie to remove sequences identified as non-templated isomiRs that are found in other regions of the genome.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-table" />&nbsp;<code>--min_rpm_filt</code>
      </td>
      <td>Minimum Reads Per Million (RPM) required for a sequence to be retained for the annotation step.</td>
      <td>
        <div><strong>Type:</strong> <code>number</code></div>
        <div><strong>Default:</strong> <code>0</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <div class="scroll-row"><FAIcon icon="fa-solid fa-percent" />&nbsp;<code>--min_relative_abundance_filt</code></div>
      </td>
      <td>Minimum relative abundance required for an isomiR to be retained.</td>
      <td>
        <div><strong>Type:</strong> <code>number</code></div>
        <div><strong>Default:</strong> <code>0.01</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-copy" />&nbsp;<code>--min_samples_filt</code>
      </td>
      <td>Minimum number of samples in which a given sequence must reach the <code>--min_rpm_filt</code> or <code>--min_relative_abundance_filt</code> threshold to be considered a valid isomiR.</td>
      <td>
        <div><strong>Type:</strong> <code>integer</code></div>
        <div><strong>Default:</strong> <code>2</code></div>
      </td>
    </tr>

  </tbody>
</table>

## <FAIcon icon="fa-solid fa-globe" className="fa-1x" /> Global analysis options

Options related to the global analysis of the results obtained at the different steps of the pipeline.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-table" />&nbsp;<code>--global_matrix</code>
      </td>
      <td>Boolean specifying whether to generate presence/absence and log2FC matrices of miRNAs based on the results of the contrasted comparisons in the differential expression analyses.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-table" />&nbsp;<code>--global_fields</code>
      </td>
      <td>Comma-separated list of metadata fields used to generate comparison identifiers.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
        <div class="scroll-row"><strong>Pattern:</strong> <code>^[A-Za-z0-9_]+(,[A-Za-z0-9_]+)*$</code></div>
        <div class="scroll-row"><strong>Default:</strong> <code>Species,Treatment,Level,Time,Cultivar,Tissue,Stage,Genotype</code></div>
      </td>
    </tr>
  </tbody>
</table>

## <FAIcon icon="fa-solid fa-forward" /> Process skipping options

Options to skip various steps within the workflow.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward" />&nbsp;<code>--skip_trimming</code>
      </td>
      <td>Skip trimming. Use this option only if the input libraries have already been trimmed and contain only clean reads composed exclusively of A, C, G, and T bases.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward" />&nbsp;<code>--skip_fastqc</code>
      </td>
      <td>Skip FastQC quality control.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward" />&nbsp;<code>--skip_multiqc</code>
      </td>
      <td>Skip MultiQC report generation.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward" />&nbsp;<code>--skip_qc_trim</code>
      </td>
      <td>Skip FastQC and MultiQC on trimmed reads.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-forward" />&nbsp;<code>--skip_annotation</code>
      </td>
      <td>Skip miRNA annotation of differentially expressed sequences.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
  </tbody>
</table>


## <FAIcon icon="fa-solid fa-gear" className="fa-1x" /> Generic options

General parameters for pipeline configuration and metadata.

<table class="base-table param-table">
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>Info</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-tag" />&nbsp;<code>--version</code>
      </td>
      <td>Display version and exit.</td>
      <td>
        <div><strong>Type:</strong> <code>boolean</code></div>
      </td>
    </tr>
    <tr>
      <td>
        <FAIcon icon="fa-solid fa-gear" />&nbsp;<code>--custom_config</code>
      </td>
      <td>Path to an additional Nextflow configuration file to override or extend the default pipeline settings.</td>
      <td>
        <div><strong>Type:</strong> <code>string</code></div>
      </td>
    </tr>
  </tbody>
</table>