# Target Genes

The ChIP-Atlas [Target Genes](https://chip-atlas.org/target_genes) feature predicts genes directly regulated by a queried protein from public ChIP-seq binding profiles around transcription start sites.

Target genes are defined as genes whose TSS overlaps a peak interval within `+/- 1 kb`, `+/- 5 kb`, or `+/- 10 kb`.

## Methods

1. Peak-call data:
   BED4-formatted peak calls from [primary processing](Data-Processing-and-Annotation) are used with:
   - MACS2 `Q-value < 1e-05`
   - antigen class `TFs and others`
2. TSS library:
   TSS locations and gene symbols are taken from `refFlat` files available from the [UCSC FTP site](http://hgdownload.cse.ucsc.edu/goldenPath).
   Only protein-coding genes are used.
3. STRING library:
   Protein-gene interaction data are taken from [STRING](http://string-db.org) files `protein.actions.v10.txt.gz` and `protein.aliases.v10.txt.gz`.
4. Processing:
   - `bedtools window` identifies overlaps between peaks and TSSs using `-w 1000`, `-w 5000`, or `-w 10000`
   - peak calls from the same antigen are aggregated
   - if multiple peaks from a single SRX overlap one gene, the highest MACS2 score is used
   - the leftmost `Average` column stores the mean MACS2 score per gene
   - the rightmost `STRING` column stores STRING interaction scores

Protein-gene interactions are extracted when all of the following are true:

- `item_id_a` equals the query antigen
- `item_id_b` equals the target gene
- `mode` equals `"expression"`
- `a_is_acting` equals `"1"`

## Related Downloads

Download patterns for Target Genes output files are described on [Downloads](Downloads).
