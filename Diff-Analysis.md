# Diff Analysis

ChIP-Atlas [Diff Analysis](https://chip-atlas.org/diff_analysis) identifies differential peak regions (DPRs) from ChIP/ATAC/DNase-seq data and differentially methylated regions (DMRs) from Bisulfite-seq data.

Programmatic usage is documented in [Perform Diff Analysis programmatically](Perform-Diff-Analysis-Programmatically).

## Requirements and acceptable data

### Experiment type

- `ChIP/ATAC/DNase-seq`: detect DPRs
- `Bisulfite-seq`: detect DMRs

### Experiment IDs

Accepted identifiers include:

- experiment IDs from [NCBI](http://www.ncbi.nlm.nih.gov/), [ENA](http://www.ebi.ac.uk/ena), or [DDBJ](http://www.ddbj.nig.ac.jp/index-e.html)
- GEO accessions from [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/)
- publicly accessible URLs pointing to user-hosted datasets

### URL format for ChIP/ATAC/DNase-seq

Each line must contain:

- a BigWig file with integer-valued read coverage
- a BED file with peak calls
- the total number of mapped reads

Example:

```text
https://chip-atlas.dbcls.jp/data/manual/examples/sample_A1.bw  https://chip-atlas.dbcls.jp/data/manual/examples/sample_A1.bed  205201674
https://chip-atlas.dbcls.jp/data/manual/examples/sample_A2.bw  https://chip-atlas.dbcls.jp/data/manual/examples/sample_A2.bed  208332830
```

### URL format for Bisulfite-seq

BigWig files should describe methylation rates from 0 to 1:

```text
https://chip-atlas.dbcls.jp/data/manual/examples/sample_A3.bw
```

The Dataset Search tool is useful for locating experiment IDs of interest.

## Methods

### Detection of differential peak regions

1. BigWig and BED files recorded in ChIP-Atlas are identified from submitted IDs.
2. BigWig files are converted to bedGraph.
3. Raw read coverage is reconstructed from total mapped read counts.
4. The genome is segmented from the peak regions in the query datasets.
5. Read counts are aggregated into an `m x n` matrix.
6. Differential analysis is performed with `edgeR` in R.
7. Results are summarized in BED format with genomic coordinates and statistics.

This workflow is conceptually related to DiffBind but does not require BAM files.

### Detection of differentially methylated regions

1. BigWig methylation data are converted to bedGraph.
2. Methylation levels are aggregated with `metilene_input.pl` from [metilene](http://legacy.bioinf.uni-leipzig.de/Software/metilene/).
3. DMRs are detected with `metilene` using default parameters.
4. Results are reported in BED format with statistical annotations.

## Output files

Results are returned as a ZIP archive containing:

- `.igv.xml`: IGV session file
- `.log`: analysis log
- `.bed`: DPRs or DMRs in BED9 format
- `.igv.bed`: BED9 plus GFF3 format for IGV visualization
