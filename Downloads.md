# Downloads

This page summarizes download URL patterns and metadata table schemas used across ChIP-Atlas.

## Data for each SRX

All experiments recorded in ChIP-Atlas are listed in [experimentList.tab](https://chip-atlas.dbcls.jp/data/metadata/experimentList.tab).

### BigWig

ChIP-seq, ATAC-seq, and DNase-seq:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bw/[Experimental_ID].bw
```

Bisulfite-seq:

- methylation rate

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/methyl/[Experimental_ID].methyl.bw
```

- coverage

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/cover/[Experimental_ID].cover.bw
```

### Peak-call BED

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

### Peak-call BigBed

ChIP-seq, ATAC-seq, and DNase-seq:

```text
https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bb[Threshold]/[Experimental_ID].[Threshold].bb
```

Bisulfite-seq:

- `.../bs/hmr/BigBed/[Experimental_ID].hmr.bb`
- `.../bs/pmd/BigBed/[Experimental_ID].pmd.bb`
- `.../bs/hypermr/BigBed/[Experimental_ID].hypermr.bb`

## Assembled peak-call data used in Peak Browser

```text
https://chip-atlas.dbcls.jp/data/[Genome]/assembled/[File_name].bed
```

Available genome and file-name combinations are listed in [fileList.tab](https://chip-atlas.dbcls.jp/data/metadata/fileList.tab).

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/assembled/Oth.ALL.05.GATA2.AllCell.bed
```

## Lighter version of all peak-call data

Prebuilt light peak sets are available for:

- `hg38`, `hg19`
- `mm10`, `mm9`
- `rn6`
- `dm6`, `dm3`
- `ce11`, `ce10`
- `sacCer3`

The original monolithic document listed each direct link explicitly. If you want, those direct download matrices can also be restored on this page.

### Table schema of light peak files

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Chromosome | `chr12` |
| 2 | Begin | `1234` |
| 3 | End | `5678` |
| 4 | SRX | `SRX344646` |
| 5 | `-10 x log10(MACS2 Q-value)` | `345` |

## Analyzed data used in Target Genes

```text
https://chip-atlas.dbcls.jp/data/[Genome]/target/[Protein].[Distance].tsv
```

- `Protein` is listed in [analysisList.tab](https://chip-atlas.dbcls.jp/data/metadata/analysisList.tab)
- `Distance` is `1`, `5`, or `10` kb from TSS

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/target/POU5F1.5.tsv
```

## Analyzed data used in Colocalization

```text
https://chip-atlas.dbcls.jp/data/[Genome]/colo/[Protein].[Cell_type_class].tsv
```

- `Protein` and `Cell_type_class` are listed in [analysisList.tab](https://chip-atlas.dbcls.jp/data/metadata/analysisList.tab)
- spaces in cell-type class names must be replaced with underscores

Example:

```text
https://chip-atlas.dbcls.jp/data/hg19/colo/POU5F1.Pluripotent_stem_cell.tsv
```

## Metadata table schemas

### experimentList.tab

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

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Antigen | `POU5F1` |
| 2 | Cell type class in Colocalization | `Epidermis, Pluripotent stem cell` |
| 3 | Recorded in Target Genes | `+` |
| 4 | Genome assembly | `hg19` |

### antigenList.tab

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Genome assembly | `hg19` |
| 2 | Track type class | `TFs and others` |
| 3 | Track type | `POU5F1` |
| 4 | Number of experiments | `24` |
| 5 | Experimental IDs included | `SRX011571,...` |

### celltypeList.tab

| Column | Description | Example |
|--------|-------------|---------|
| 1 | Genome assembly | `hg19` |
| 2 | Cell type class | `Prostate` |
| 3 | Cell type | `VCaP` |
| 4 | Number of experiments | `185` |
| 5 | Experimental IDs included | `SRX020917,...` |
