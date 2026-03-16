# Downloads

This page summarizes downloadable data in ChIP-Atlas and the metadata tables needed to interpret them.

## Download by data type

### Per-experiment files

Use these files when you want data for a specific SRX experiment.
Available experiments: [experimentList.tab][experiment_list] ([schema](#experimentlisttab))

#### BigWig signal tracks

ChIP-seq, ATAC-seq, and DNase-seq:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bw/[Experimental_ID].bw
```

Bisulfite-seq methylation rate:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/methyl/[Experimental_ID].methyl.bw
```

Bisulfite-seq coverage:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/cover/[Experimental_ID].cover.bw
```

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/eachData/bw/SRX097088.bw
```

#### Peak-call BED files

ChIP-seq, ATAC-seq, and DNase-seq:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bed[Threshold]/[Experimental_ID].[Threshold].bed
```

`Threshold` is `05`, `10`, or `20`.

Bisulfite-seq:

- hypo MR

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hmr/Bed/[Experimental_ID].hmr.bed
```

- partial MR

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/pmd/Bed/[Experimental_ID].pmd.bed
```

- hyper MR

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hypermr/Bed/[Experimental_ID].hypermr.bed
```

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/eachData/bed05/SRX097088.05.bed
```

#### Peak-call BigBed files

ChIP-seq, ATAC-seq, and DNase-seq:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bb[Threshold]/[Experimental_ID].[Threshold].bb
```

Bisulfite-seq:

- `https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hmr/BigBed/[Experimental_ID].hmr.bb`
- `https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/pmd/BigBed/[Experimental_ID].pmd.bb`
- `https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hypermr/BigBed/[Experimental_ID].hypermr.bb`

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/eachData/bb05/SRX097088.05.bb
```

### Assembled peak files for Peak Browser

Use these files when you want combined peak-call data grouped by antigen, cell type, and threshold for [Peak Browser](Peak-Browser).
Available combinations: [fileList.tab][file_list] ([schema](#filelisttab))

#### Assembled peak-call BED

```text
https://chip-atlas.dbcls.jp/data/[Genome]/assembled/[File_name].bed
```

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/assembled/Oth.ALL.05.GATA2.AllCell.bed
```

#### Light all-peaks files

These files provide lighter versions of large assembled peak collections.
Schema: [light all-peaks file schema](#light-all-peaks-file-schema)

Download links:

| Genome | Q < 1E-05 | Q < 1E-10 | Q < 1E-20 | Q < 1E-50 | WGBS |
|--------|-----------|-----------|-----------|-----------|------|
| hg38 | [⬇][allpeaks_hg38_05] | [⬇][allpeaks_hg38_10] | [⬇][allpeaks_hg38_20] | [⬇][allpeaks_hg38_50] | [⬇][allpeaks_hg38_bs] |
| hg19 | [⬇][allpeaks_hg19_05] | [⬇][allpeaks_hg19_10] | [⬇][allpeaks_hg19_20] | [⬇][allpeaks_hg19_50] | [⬇][allpeaks_hg19_bs] |
| mm10 | [⬇][allpeaks_mm10_05] | [⬇][allpeaks_mm10_10] | [⬇][allpeaks_mm10_20] | [⬇][allpeaks_mm10_50] | [⬇][allpeaks_mm10_bs] |
| mm9 | [⬇][allpeaks_mm9_05] | [⬇][allpeaks_mm9_10] | [⬇][allpeaks_mm9_20] | [⬇][allpeaks_mm9_50] | [⬇][allpeaks_mm9_bs] |
| rn6 | [⬇][allpeaks_rn6_05] | [⬇][allpeaks_rn6_10] | [⬇][allpeaks_rn6_20] | [⬇][allpeaks_rn6_50] | [⬇][allpeaks_rn6_bs] |
| dm6 | [⬇][allpeaks_dm6_05] | [⬇][allpeaks_dm6_10] | [⬇][allpeaks_dm6_20] | [⬇][allpeaks_dm6_50] | [⬇][allpeaks_dm6_bs] |
| dm3 | [⬇][allpeaks_dm3_05] | [⬇][allpeaks_dm3_10] | [⬇][allpeaks_dm3_20] | [⬇][allpeaks_dm3_50] | [⬇][allpeaks_dm3_bs] |
| ce11 | [⬇][allpeaks_ce11_05] | [⬇][allpeaks_ce11_10] | [⬇][allpeaks_ce11_20] | [⬇][allpeaks_ce11_50] | [⬇][allpeaks_ce11_bs] |
| ce10 | [⬇][allpeaks_ce10_05] | [⬇][allpeaks_ce10_10] | [⬇][allpeaks_ce10_20] | [⬇][allpeaks_ce10_50] | [⬇][allpeaks_ce10_bs] |
| sacCer3 | [⬇][allpeaks_sacCer3_05] | [⬇][allpeaks_sacCer3_10] | [⬇][allpeaks_sacCer3_20] | [⬇][allpeaks_sacCer3_50] | [⬇][allpeaks_sacCer3_bs] |

`Q` indicates the MACS2 Q-value threshold.

##### Light all-peaks file schema

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Chromosome | `chr12` |
| 2 | Begin | `1234` |
| 3 | End | `5678` |
| 4 | SRX | `SRX344646` |
| 5 | `-10 x log10(MACS2 Q-value)` | `345` |

### Analysis result tables

Use these files when you want precomputed analysis outputs.
Available proteins and parameter combinations: [analysisList.tab][analysis_list] ([schema](#analysislisttab))

#### Target Genes tables

```text
https://chip-atlas.dbcls.jp/data/[Genome]/target/[Protein].[Distance].tsv
```

- `Protein` is listed in [analysisList.tab][analysis_list]
- `Protein` is listed in [analysisList.tab][analysis_list] ([schema](#analysislisttab))
- `Distance` is `1`, `5`, or `10` kb from TSS

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/target/POU5F1.5.tsv
```

#### Colocalization tables

```text
https://chip-atlas.dbcls.jp/data/[Genome]/colo/[Protein].[Cell_type_class].tsv
```

- `Protein` and `Cell_type_class` are listed in [analysisList.tab][analysis_list] ([schema](#analysislisttab))
- spaces in cell-type class names must be replaced with underscores

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/colo/POU5F1.Pluripotent_stem_cell.tsv
```

## Metadata table schemas

### experimentList.tab

Use this table to look up per-experiment downloads and metadata for individual SRXs.
Referenced above in [Per-experiment files](#per-experiment-files).

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Experimental ID | `SRX097088` |
| 2 | Genome assembly | `hg19` |
| 3 | Track type class | `TFs and others` |
| 4 | Track type | `GATA2` |
| 5 | Cell type class | `Blood` |
| 6 | Cell type | `K-562` |
| 7 | Cell type description | `Primary Tissue=Blood|Tissue Diagnosis=Leukemia` |
| 8 | Processing logs | `30180878,82.3,42.1,6691` |
| 9 | Title | `GSM722415: GATA2 K562` |
| 10- | Metadata | `source_name=GATA2 ChIP-seq K562` |

### fileList.tab

Use this table to find assembled peak files for Peak Browser.
Referenced above in [Assembled peak files for Peak Browser](#assembled-peak-files-for-peak-browser).

| Column | Description | Example |
|--------|-------------|---------|
| 1 | File name | `Oth.ALL.05.GATA2.AllCell` |
| 2 | Genome assembly | `hg19` |
| 3 | Track type class | `TFs and others` |
| 4 | Track type | `GATA2` |
| 5 | Cell type class | `All cell types` |
| 6 | Cell type | `-` |
| 7 | Threshold | `05` |
| 8 | Experimental IDs included | `SRX070877,SRX150427,...` |

### analysisList.tab

Use this table to find valid Target Genes and Colocalization download parameters.
Referenced above in [Analysis result tables](#analysis-result-tables).

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Antigen | `POU5F1` |
| 2 | Cell type class in Colocalization | `Epidermis, Pluripotent stem cell` |
| 3 | Recorded in Target Genes | `+` |
| 4 | Genome assembly | `hg19` |

### antigenList.tab

This table summarizes available antigens by genome assembly and track-type class.
It is useful when exploring supported proteins across downloads and analyses.

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Genome assembly | `hg19` |
| 2 | Track type class | `TFs and others` |
| 3 | Track type | `POU5F1` |
| 4 | Number of experiments | `24` |
| 5 | Experimental IDs included | `SRX011571,...` |

### celltypeList.tab

This table summarizes available cell types by genome assembly and cell-type class.
It is useful when exploring supported biosample contexts across downloads and analyses.

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Genome assembly | `hg19` |
| 2 | Cell type class | `Prostate` |
| 3 | Cell type | `VCaP` |
| 4 | Number of experiments | `185` |
| 5 | Experimental IDs included | `SRX020917,...` |

[experiment_list]: https://chip-atlas.dbcls.jp/data/metadata/experimentList.tab
[file_list]: https://chip-atlas.dbcls.jp/data/metadata/fileList.tab
[analysis_list]: https://chip-atlas.dbcls.jp/data/metadata/analysisList.tab
[allpeaks_hg19_05]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.05.bed.gz
[allpeaks_hg19_10]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.10.bed.gz
[allpeaks_hg19_20]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.20.bed.gz
[allpeaks_hg19_50]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.50.bed.gz
[allpeaks_hg19_bs]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.bs.bed.gz
[allpeaks_hg38_05]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.05.bed.gz
[allpeaks_hg38_10]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.10.bed.gz
[allpeaks_hg38_20]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.20.bed.gz
[allpeaks_hg38_50]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.50.bed.gz
[allpeaks_hg38_bs]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.bs.bed.gz
[allpeaks_mm9_05]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.05.bed.gz
[allpeaks_mm9_10]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.10.bed.gz
[allpeaks_mm9_20]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.20.bed.gz
[allpeaks_mm9_50]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.50.bed.gz
[allpeaks_mm9_bs]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.bs.bed.gz
[allpeaks_mm10_05]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.05.bed.gz
[allpeaks_mm10_10]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.10.bed.gz
[allpeaks_mm10_20]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.20.bed.gz
[allpeaks_mm10_50]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.50.bed.gz
[allpeaks_mm10_bs]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.bs.bed.gz
[allpeaks_rn6_05]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.05.bed.gz
[allpeaks_rn6_10]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.10.bed.gz
[allpeaks_rn6_20]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.20.bed.gz
[allpeaks_rn6_50]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.50.bed.gz
[allpeaks_rn6_bs]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.bs.bed.gz
[allpeaks_dm3_05]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.05.bed.gz
[allpeaks_dm3_10]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.10.bed.gz
[allpeaks_dm3_20]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.20.bed.gz
[allpeaks_dm3_50]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.50.bed.gz
[allpeaks_dm3_bs]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.bs.bed.gz
[allpeaks_dm6_05]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.05.bed.gz
[allpeaks_dm6_10]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.10.bed.gz
[allpeaks_dm6_20]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.20.bed.gz
[allpeaks_dm6_50]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.50.bed.gz
[allpeaks_dm6_bs]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.bs.bed.gz
[allpeaks_ce10_05]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.05.bed.gz
[allpeaks_ce10_10]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.10.bed.gz
[allpeaks_ce10_20]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.20.bed.gz
[allpeaks_ce10_50]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.50.bed.gz
[allpeaks_ce10_bs]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.bs.bed.gz
[allpeaks_ce11_05]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.05.bed.gz
[allpeaks_ce11_10]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.10.bed.gz
[allpeaks_ce11_20]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.20.bed.gz
[allpeaks_ce11_50]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.50.bed.gz
[allpeaks_ce11_bs]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.bs.bed.gz
[allpeaks_sacCer3_05]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.05.bed.gz
[allpeaks_sacCer3_10]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.10.bed.gz
[allpeaks_sacCer3_20]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.20.bed.gz
[allpeaks_sacCer3_50]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.50.bed.gz
[allpeaks_sacCer3_bs]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.bs.bed.gz
