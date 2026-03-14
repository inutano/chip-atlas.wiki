# Peak Browser

ChIP-Atlas [Peak Browser](https://chip-atlas.org/peak_browser) allows users to inspect public ChIP-seq, ATAC-seq, DNase-seq, and Bisulfite-seq peak datasets in [IGV](https://igv.org/doc/desktop/).

Peak-call data generated during [primary processing](Data-Processing-and-Annotation) are concatenated and converted into BED9 plus GFF3-compatible format for visualization.

## BED9 file schema

| Column | Description | Example |
|--------|-------------|---------|
| Header | Track name and link URL | `(Strings)` |
| 1 | Chromosome | `chr12` |
| 2 | Begin | `1234` |
| 3 | End | `5678` |
| 4 | Sample metadata in GFF3 attribute format | `(Strings)` |
| 5 | `-10 x log10(MACS2 Q-value)` | `345` |
| 6 | `.` | `.` |
| 7 | Begin, same as column 2 | `1234` |
| 8 | End, same as column 3 | `5678` |
| 9 | Color code | `255,61,0` |

Notes:

- Column 4 stores accession numbers, titles, and Biosample-derived attributes that IGV can display on hover.
- Column 9 encodes a heatmap color from the MACS2 score:
  blue at 0, green at 500, red at 1000.

Download locations for assembled BED9-compatible peak data are summarized on [Downloads](Downloads).

## Annotation tracks

Peak Browser also supports annotation tracks that can be overlaid with experimental peaks.

| Genome | hg38 | hg19 | mm10 | mm9 | rn6 | dm6 | dm3 | ce11 | ce10 | sacCer3 |
|--------|------|------|------|-----|-----|-----|-----|------|------|---------|
| ENCODE Hi-C | o | o | o | o |  |  |  |  |  |  |
| GTEx eQTL | o | o |  |  |  |  |  |  |  |  |
| ChromHMM | o | o | o | o |  |  |  |  |  |  |
| CAGE | o | o | o | o |  |  |  |  |  |  |
| FANTOM5 enhancers | o | o |  |  |  |  |  |  |  |  |
| JASPAR TF motifs | o | o | o | o |  | o | o | o | o | o |
| GWAS Catalog | o | o |  |  |  |  |  |  |  |  |
| ClinVar | o | o |  |  |  |  |  |  |  |  |
| Orphanet | o | o |  |  |  |  |  |  |  |  |
| MGI Phenotype |  |  | o | o |  |  |  |  |  |  |
| PhastCons | o | o | o | o | o | o | o | o | o | o |
| RepeatMasker | o | o | o | o | o | o | o | o | o |  |
| RNA-seq | o | o | o | o |  | o | o |  |  |  |
| Ensembl genes | o | o | o | o | o | o | o | o | o | o |
| GENCODE genes | o | o | o | o |  |  |  |  |  |  |
| ENCODE Blacklist | o | o | o | o |  | o | o | o | o |  |
| CpG Islands | o | o | o | o | o | o | o | o | o |  |

References for these tracks were originally listed in the monolithic documentation page; if you want them restored per-track on this page, they can be added later.

## Related Pages

- [Downloads](Downloads)
- [External Genome Browser](External-Genome-Browser)
