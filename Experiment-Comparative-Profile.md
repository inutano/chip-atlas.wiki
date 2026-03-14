# Experiment Comparative Profile

Experiment Comparative Profile is a quality-control panel shown at the bottom of each detailed experiment page, for example:

- `https://chip-atlas.org/view?id=SRX018625`

It contextualizes one experiment against the cohort of experiments from the same assay type.

## Components

### Read and Peak Distribution

For each experiment type, ChIP-Atlas summarizes:

- sequencing read counts
- numbers of detected peaks

For ChIP-seq, distributions are further grouped by antigen class such as histone marks, TFs and others, RNA polymerase, and input controls.

Peak counts are calculated as follows:

- ChIP-seq, ATAC-seq, and DNase-seq:
  peaks with MACS2 score `< 50`
- Bisulfite-seq:
  hypermethylated regions identified with [MethPipe](https://smithlabresearch.org/software/methpipe/)

The distributions are displayed as violin plots with overlaid box plots.
The selected experiment is marked by an orange horizontal line.

### Correlation-Based Clustering

For experiments sharing the same biological context, pairwise Pearson correlations of BigWig signal profiles are computed and visualized with [deepTools](https://deeptools.readthedocs.io/en/latest/).

The context is defined by:

- the same genome assembly
- the same cell type
- for ChIP-seq, the same antigen

BigWig files are summarized in 10 kb bins with `multiBigwigSummary`, for example:

```bash
multiBigwigSummary bins -b srx1.bw srx2.bw srx3.bw -o results.npz
```

The resulting matrix is then passed to `plotCorrelation`, for example:

```bash
plotCorrelation -in results.npz -c pearson -p heatmap -o plot.png --outFileCorMatrix
```

Within the heatmap, arrowheads indicate the selected experiment, and their colors represent the median correlation coefficient of the cluster containing that experiment.
