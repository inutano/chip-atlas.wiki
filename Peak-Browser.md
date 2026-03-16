# Peak Browser

ChIP-Atlas [Peak Browser][peak_browser] allows users to inspect public ChIP-seq, ATAC-seq, DNase-seq, and Bisulfite-seq peak datasets in [IGV][igv].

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
| [ENCODE Hi-C][encode_hic_reference] | o | o | o | o |  |  |  |  |  |  |
| [GTEx eQTL][gtex_eqtl_reference] | o | o |  |  |  |  |  |  |  |  |
| [ChromHMM][chromhmm_reference] | o | o | o | o |  |  |  |  |  |  |
| [CAGE][cage_reference] | o | o | o | o |  |  |  |  |  |  |
| [FANTOM5 enhancers][fantom5_enhancers_reference] | o | o |  |  |  |  |  |  |  |  |
| [JASPAR TF motifs][jaspar_reference] | o | o | o | o |  | o | o | o | o | o |
| [GWAS Catalog][gwas_catalog_reference] | o | o |  |  |  |  |  |  |  |  |
| [ClinVar][clinvar_reference] | o | o |  |  |  |  |  |  |  |  |
| [Orphanet][orphanet_reference] | o | o |  |  |  |  |  |  |  |  |
| [MGI Phenotype][mgi_phenotype_reference] |  |  | o | o |  |  |  |  |  |  |
| [PhastCons][phastcons_reference] | o | o | o | o | o | o | o | o | o | o |
| [RepeatMasker][repeatmasker_reference] | o | o | o | o | o | o | o | o | o |  |
| RNA-seq [[1][rna_seq_reference_1], [2][rna_seq_reference_2], [3][rna_seq_reference_3], [4][rna_seq_reference_4]] | o | o | o | o |  | o | o |  |  |  |
| [Ensembl genes][ensembl_reference] | o | o | o | o | o | o | o | o | o | o |
| [GENCODE genes][gencode_reference] | o | o | o | o |  |  |  |  |  |  |
| [ENCODE Blacklist][encode_blacklist_reference] | o | o | o | o |  | o | o | o | o |  |
| [CpG Islands][cpg_islands_reference] | o | o | o | o | o | o | o | o | o |  |

## Related Pages

- [Downloads](Downloads)
- [External (UCSC) Genome Browser](External-Genome-Browser)

[peak_browser]: https://chip-atlas.org/peak_browser
[igv]: https://igv.org/doc/desktop/
[encode_hic_reference]: https://doi.org/10.1093/nar/gkz1062
[gtex_eqtl_reference]: https://doi.org/10.1126/science.aaz1776
[chromhmm_reference]: https://doi.org/10.1038/nature09906
[cage_reference]: https://doi.org/10.1093/nar/gkae1047
[fantom5_enhancers_reference]: https://doi.org/10.1038/nature12787
[jaspar_reference]: https://doi.org/10.1093/nar/gkad1059
[gwas_catalog_reference]: https://doi.org/10.1093/nar/gkac1010
[clinvar_reference]: https://doi.org/10.1093/nar/gkz972
[orphanet_reference]: https://doi.org/10.1038/s41431-019-0508-0
[mgi_phenotype_reference]: https://doi.org/10.1093/nar/gkaa1083
[phastcons_reference]: https://doi.org/10.1101/gr.3715005
[repeatmasker_reference]: https://doi.org/10.1186/s13100-015-0041-9
[rna_seq_reference_1]: https://doi.org/10.1093/nar/gkz1062
[rna_seq_reference_2]: https://doi.org/10.1126/science.aaz1776
[rna_seq_reference_3]: https://doi.org/10.1093/nar/gkab971
[rna_seq_reference_4]: https://doi.org/10.1101/gr.159384.113
[ensembl_reference]: https://doi.org/10.1093/nar/gkac958
[gencode_reference]: https://doi.org/10.1093/nar/gkaa1087
[encode_blacklist_reference]: https://doi.org/10.1038/s41598-019-45839-z
[cpg_islands_reference]: https://genome-source.gi.ucsc.edu/gitlist/kent.git/tree/master/src/utils/cpgIslandExt/
