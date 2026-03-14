# Colocalization

The ChIP-Atlas [Colocalization](https://chip-atlas.org/colo) feature predicts potential co-association partners of a given TF by comparing public ChIP-seq binding profiles.

This feature is based on the CoLo algorithm.

## Concept

Many TFs cooperate in complexes and therefore show similar binding profiles across the genome.
CoLo evaluates pairwise similarity among experiments within the same cell-type class.

## Algorithm

BED4-formatted peak-call data from [primary processing](Data-Processing-and-Annotation) are analyzed after MACS2 scores in each BED4 file are fit to a Gaussian distribution.

Each peak set is divided into three binding-level groups:

- `H` for `Z-score > 0.5`
- `M` for `-0.5 <= Z-score <= 0.5`
- `L` for `Z-score < -0.5`

For two SRXs, CoLo evaluates all nine combinations:

```text
[H / M / L of SRX_1] x [H / M / L of SRX_2]
```

Each combination yields a Boolean similarity indicator.

## Methods

1. Peak-call data:
   Same source as [Target Genes](Target-Genes), using public TF-oriented peak calls.
2. STRING library:
   Same STRING resource used in [Target Genes](Target-Genes).
3. Similarity scoring:

| SRX_1 | SRX_2 | Score |
|:-----:|:-----:|:-----:|
| H | H | 9 |
| H | M | 6 |
| H | L | 3 |
| M | H | 6 |
| M | M | 4 |
| M | L | 2 |
| L | H | 3 |
| L | M | 2 |
| L | L | 1 |

If multiple combinations are observed between two experiments, the highest score is adopted.

Output conventions:

- scores from 1 to 9 are shown as a blue-to-green-to-red gradient
- if all nine combinations are false, the result is gray
- `Average` at the far left is the mean CoLo score for each protein
- `STRING` at the far right is the STRING protein-protein interaction score

Protein-protein interactions are extracted when:

- `item_id_a` equals the query antigen
- `item_id_b` equals the co-association partner
- `mode` equals `"binding"`

## Related Downloads

Download patterns for Colocalization output files are described on [Downloads](Downloads).
