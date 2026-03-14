# Enrichment Analysis

ChIP-Atlas [Enrichment Analysis](https://chip-atlas.org/enrichment_analysis) accepts three types of query input:

- genomic regions in BED format
- gene lists using supported identifiers
- gene count tables in CSV or TSV format

It can evaluate enrichment against a random background, another BED file, a reference gene set, or gene-level expression changes between two conditions.

Programmatic usage is documented in [Perform Enrichment Analysis programmatically](Perform-Enrichment-Analysis-Programmatically).

## Requirements and acceptable data

### Reference peak-call data

Reference peak-call data specified in panels 1-3 of the submission form are the comprehensive peak resources described in [Peak Browser](Peak-Browser).
Restricting antigen class and cell-type class reduces turnaround time.

### Genomic regions

Submitted BED files must follow the [UCSC BED format](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) and contain at least three tab-delimited columns:

```text
chr1    1435385    1436458
chrX    4634643    4635798
```

Header lines and columns beyond column 3 are ignored.

Supported assemblies:

- `hg38`, `hg19`
- `mm10`, `mm9`
- `rn6`
- `dm6`, `dm3`
- `ce11`, `ce10`
- `sacCer3`

Other assemblies should be converted in advance with [liftOver](https://genome.ucsc.edu/cgi-bin/hgLiftOver).

### Gene lists

Gene lists may use official gene symbols or supported IDs.
If needed, identifiers can be converted with tools such as [DAVID](https://david.ncifcrf.gov).

Supported symbol standards:

- [HGNC](http://www.genenames.org)
- [MGI](http://www.informatics.jax.org)
- [RGD](http://rgd.mcw.edu)
- [FlyBase](http://flybase.org)
- [WormBase](https://www.wormbase.org)
- [SGD](http://www.yeastgenome.org)

Additional accepted IDs:

- Ensembl IDs
- UniProt IDs
- RefSeq IDs

### Gene count tables

Gene count tables must:

- be integer-valued
- be CSV or TSV with a header row
- use gene identifiers in the first column
- use sample names with replicate suffixes such as `wt_1`, `wt_2`

Example:

```text
Gene ID,treated_1,treated_2,treated_3,untreated_1,untreated_2,untreated_3
DDX11L1,8,7,5,12,8,13
WASH7P,1512,985,1236,2342,1600,2075
```

## Methods

### A. Genomic regions and gene lists

1. Conversion to BED:
   - BED input is used directly
   - random background uses `bedtools shuffle`
   - gene lists are mapped to unique TSSs using UCSC canonical tables or organism-specific resources
2. Overlap counting:
   `bedtools intersect` counts overlaps between query-derived BED intervals and reference peak sets.
3. Statistical testing:
   Two-tailed Fisher's exact tests are performed, followed by Benjamini-Hochberg correction.
4. Fold enrichment:

```text
Fold enrichment = Column 6 / Column 7
```

Ratios greater than 1 indicate preferential association with the panel 4 input.

### B. Gene count tables

1. `DESeq2` estimates log2 fold changes between the two groups.
2. Ensembl, UniProt, and RefSeq IDs are mapped to official gene symbols.
3. Experiment-specific target gene sets are built from overlaps between peaks and loci in the chosen TSS window.
4. Following the PAGE framework, Z-scores are calculated as:

```text
Z = (S_m - mu) x sqrt(m) / delta
```

where `mu` and `delta` are the genome-wide mean and standard deviation of log2 fold changes, and `S_m` is the mean log2 fold change of a target gene set of size `m`.

Two-tailed P-values are corrected by Benjamini-Hochberg to obtain Q-values.
