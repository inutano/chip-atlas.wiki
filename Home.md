# ChIP-Atlas / Documents
Documents for computational processing in ChIP-Atlas.

## Table of Contents
1. [Data source](#data_source_doc)
2. [Primary processing](#primary_processing_doc)
3. [Data Annotation](#data_annotation_doc)
4. [Peak Browser](#peak_browser_doc)
5. [Target Genes](#target_genes_doc)
6. [Colocalization](#colocalization_doc)
7. [Enrichment Analysis](#enrichment_analysis_doc)
8. [Diff Analysis](#diff_analysis_doc)
9. [Experiment Comparative Profile](#experiment_comparative_profile_doc)
10. [Downloads](#downloads_doc)
11. [External Genome Browser](#external_genome_browser)

<a name="data_source_doc"></a>

## 1. Data source
Currently, most academic journals require that authors of studies including high-throughput sequencing must submit their raw sequence data as SRAs (Sequence Read Archives) to public repositories ([NCBI][NCBI], [DDBJ][DDBJ] or [ENA][ENA]). Each experiment is assigned an ID, called an experimental accession, beginning with SRX, DRX, or ERX (hereafter ‘[SRXs][SRX]’). To refer to corresponding ‘experiment’ and ‘biosample’ metadata in the XML format (available from [NCBI FTP site][NCBImeta]), ChIP-Atlas uses SRXs with the following criteria:

- **LIBRARY STRATEGY** == `ChIP-Seq`, `ATAC-Seq`, `DNase-Hypersensitivity`, or `Bisulfite-Seq`
- **LIBRARY_SOURCE** == `GENOMIC`
- **taxonomy_name** == `Homo sapiens`, `Mus musculus`, `Rattus norvegicus`, `Caenorhabditis elegans`, `Drosophila melanogaster`, or `Saccharomyces cerevisiae`
- **INSTRUMENT_MODEL** ~ `Illumina`, `NextSeq` or `HiSeq`

<!-- ![][dataNumber] -->

<a name="primary_processing_doc"></a>

## 2. Primary processing
### Introduction
Raw sequence data from SRXs as shown above were aligned to reference genomes with [Bowtie2][Bowtie2] before being analyzed for coverage in BigWig format and peak-calls in BED format.

### Methods

1. Binarized sequence raw data (`.sra`) for each SRX were downloaded and decoded into Fastq format with the `fastq-dump` command of [SRA Toolkit][SraToolKit] (ver 2.3.2-4) with default parameters, except for paired-end reads, which were decoded with the `--split-files` option. In an SRX including multiple runs, decoded Fastq files were concatenated into a single file.
2. Fastq files were then aligned with [Bowtie 2][bowtie2] (ver 2.2.2) using default parameters, except for paired-end reads, for which two Fastq files were specified with `-1` and `-2` options. The following genome assemblies were used for alignment and subsequent processing:

    - **hg38**, **hg19** (*H. sapiens*)
    - **mm10**, **mm9** (*M. musculus*)
    - **rn6** (*R. norvegicus*)
    - **dm6**, **dm3** (*D. melanogaster*)
    - **ce11**, **ce10** (*C. elegans*)
    - **sacCer3** (*S. cerevisiae*)

3. Resultant SAM-formatted files were converted into BAM format with [SAMtools][samtools] (ver 0.1.19; `samtools view`) and sorted (`samtools sort`) before removing PCR duplicates (`samtools rmdup`).
4. BedGraph-formatted coverage scores were calculated with [bedtools][bedtools] (ver 2.17.0; `genomeCoverageBed`) in RPM (Reads Per Million mapped reads) units with the `-scale 1000000/N` option, where *N* is the number of mapped reads after removing PCR duplicates.
5. BedGraph files were converted into BigWig format with the [UCSC][UCSCtools] `bedGraphToBigWig` tool (ver 4).
6. BAM files generated in step (3) were used for peak calling with [MACS2][MACS2] (ver 2.1.0; `macs2 callpeak`) in BED4 format. *Q*-value thresholds were set to `1e-05`, `1e-10`, or `1e-20`, with genome size parameters specified as follows:

    - hg38, hg19: `-g hs`
    - mm10, mm9: `-g mm`
    - rn6: `-g 2.15e9`
    - dm6, dm3: `-g dm`
    - ce11, ce10: `-g ce`
    - sacCer3: `-g 12100000`

    Each row in the BED4 files includes genomic coordinates in columns 1–3 and the MACS2 score (−10 × log<sub>10</sub>[MACS2 *Q*-value]) in column 4.
7. BED4 files were converted into BigBed format with the [UCSC][UCSCtools] `bedToBigBed` tool (ver 2.5).

<a name="data_annotation_doc"></a>
## 3. Data Annotation
### Introduction
Experimental materials used for each SRX were manually annotated to allow extraction of data using keywords for track types and cell types.

### Methods

1. Sample metadata for all SRXs (`biosample_set.xml`) were downloaded from the [NCBI FTP site][NCBImeta] to extract attributes for antigens and antibodies (see [here][ag_attributes]) as well as cell types and tissues (see [here][ct_attributes]).
2. According to the attribute values assigned to each SRX, antigens and cell types were manually annotated by curators trained in molecular and developmental biology. Each annotation is assigned a ‘Class’ and ‘Subclass’ as described in **antigenList.tab** ([Download][antigenList], [Table schema](#antigenList_schema)) and **celltypeList.tab** ([Download][celltypeList], [Table schema](#celltypeList_schema)).
3. Guidelines for antigen annotation:
    - **Histones**
      Based on Brno nomenclature ([PMID: 15702071][PMID_15702071]).
      (e.g., H3K4me3, H3K27ac)
    - **Gene-encoded proteins**
        - Gene symbols were recorded according to the following gene nomenclature databases (e.g., OCT3/4 → POU5F1; p53 → TP53):
            * [HGNC][HGNC] (*H. sapiens*)
            * [MGI][MGI] (*M. musculus*)
            * [RGD][RGD] (*R. norvegicus*)
            * [FlyBase][FlyBase] (*D. melanogaster*)
            * [WormBase][WormBase] (*C. elegans*)
            * [SGD][SGD] (*S. cerevisiae*)
        - Modifications such as phosphorylation were ignored.
          (e.g., phospho-SMAD3 → SMAD3)
        - If an antibody recognizes multiple molecules within a family, the first in ascending order was chosen.
          (e.g., Anti-SMAD2/3 antibody → SMAD2)
4. Criteria for cell type annotation:
    - ***H. sapiens***, ***M. musculus***, and ***R. norvegicus***:
      Cell types were mainly classified by tissue of origin. ES and iPS cells were exceptionally classified under the ‘Pluripotent stem cell’ class.

      | Cell-type class       | Cell type                        |
      |-----------------------|----------------------------------|
      | Blood                 | K-562; CD4-Positive T-Lymphocytes|
      | Breast                | MCF-7; T-47D                     |
      | Pluripotent stem cell | hESC H1; iPS cells               |

    - ***D. melanogaster***:
      Cell types were mainly classified by cell lines and developmental stages.
    - ***C. elegans***:
      Mainly classified by developmental stages.
    - ***S. cerevisiae***:
      Classified by yeast strains.
    - ***Standardized nomenclatures***

      Nomenclatures of cell lines and tissue names were standardized according to the following resources:
        - **Supplementary Table S2 in Yu et al. 2015** ([PMID: 25877200][PMID_25877200])
          → Proposed unified cell-line names
        - **[ATCC]**
          → A nonprofit repository providing standardized cell line information
        - **[MeSH]** (Medical Subject Headings)
          → Controlled vocabulary for tissue and anatomical terms
        - **[FlyBase]**
          → Authoritative resource for *D. melanogaster* cell lines
      (e.g., MDA-231, MDA231, MDAMB231 → MDA-MB-231)
5. Antigens or cell types were classified into the ‘Uncategorized’ class if curators could not interpret attribute values.
6. Antigens or cell types were classified into the ‘No description’ class if no attribute values were provided.

<a name="peak_browser_doc"></a>

## 4. Peak Browser

ChIP-Atlas **[Peak Browser][pb]** allows users to browse multiple ChIP-seq peak-call datasets, including transcription factors (TFs) and histone modifications, as well as ATAC-seq, DNase-seq, and Bisulfite-seq data on the genome browser [IGV][IGV]. This functionality facilitates the identification of cis-regulatory elements, regulatory proteins, and epigenetic states of genomic regions of interest.

BED4-formatted peak-call data generated in [Section 2](#colocalization_doc) were concatenated and converted into **BED9 + GFF3-compatible format** for visualization on IGV. The resulting BED9 files are available for download from the Peak Browser web page.

### BED9 file schema

| Column     | Description                             | Example   |
|------------|-----------------------------------------|-----------|
| Header     | Track name and link URL                 | (Strings) |
| Column 1   | Chromosome                              | chr12     |
| Column 2   | Begin                                   | 1234      |
| Column 3   | End                                     | 5678      |
| Column 4*  | Sample metadata                         | (Strings) |
| Column 5   | –10 × log<sub>10</sub>(MACS2 *Q*-value)| 345       |
| Column 6   | .                                       | .         |
| Column 7   | Begin (= Column 2)                      | 1234      |
| Column 8   | End (= Column 3)                        | 5678      |
| Column 9** | Color code                              | 255,61,0  |

- \* **Column 4**

  Sample metadata are described in **GFF3 attribute format**, enabling IGV to display annotated antigens and cell types.
  When hovering over a peak, IGV shows the accession number, experiment title, and all attribute values provided in the Biosample metadata for the corresponding SRX.

- \*\* **Column 9**

  Heatmap color codes represent the MACS2 score in Column 5.
  If the MACS2 score is 0, 500, or 1000, the corresponding colors are blue, green, or red, respectively.

To find the URLs of the BED9 files, see **Assembled Peak-call data used in “Peak Browser”** ([here](#peak_browser_url)) in **Section 10**.

### Annotation tracks

In addition to experimental peak-call tracks, users can overlay **Annotation Tracks** in the Peak Browser to visualize functional genomic annotations within regions of interest.

Available annotation tracks are summarized below:

| Genome            | hg38 | hg19 | mm10 | mm9 | rn6 | dm6 | dm3 | ce11 | ce10 | sacCer3 |
|-------------------|------|------|------|-----|-----|-----|-----|------|------|---------|
| [ENCODE Hi-C][Hi-C_ref]               | ○ | ○ | ○ | ○ |     |     |     |      |      |         |
| [GTEx eQTL][eQTL_ref]                 | ○ | ○ |      |     |     |     |     |      |      |         |
| [ChromHMM][ChromHMM_ref]              | ○ | ○ | ○ | ○ |     |     |     |      |      |         |
| [CAGE][fantabio_ref]|○ | ○ | ○ | ○ | | | | | | |
| [FANTOM5 enhancers][FANTOM5_enhancers_ref] | ○ | ○ |      |     |     |     |     |      |      |         |
| [JASPAR TF motifs][JASPAR_ref]        | ○ | ○ | ○ | ○ |     | ○ | ○ | ○ | ○ | ○ |
| [GWAS Catalog][GWAS_ref]              | ○ | ○ |      |     |     |     |     |      |      |         |
| [ClinVar][ClinVar_ref]                | ○ | ○ |      |     |     |     |     |      |      |         |
| [Orphanet][Orphanet_ref]              | ○ | ○ |      |     |     |     |     |      |      |         |
| [MGI Phenotype][MGI_ref]              |      |      | ○ | ○ |     |     |     |      |      |         |
| [PhastCons][PhastCons_ref]            | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| [RepeatMasker][RepeatMasker_ref]      | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |         |
| RNA-seq<sup>[1][RNA-seq_ref1],[2][RNA-seq_ref2],[3][RNA-seq_ref3],[4][RNA-seq_ref4]</sup> | ○ | ○ | ○ | ○ |     | ○ | ○ |      |      |         |
| [Ensembl genes][Ensembl_ref]          | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| [GENCODE genes][GENECODE_ref]         | ○ | ○ | ○ | ○ |     |     |     |      |      |         |
| [ENCODE Blacklist][Blacklist_ref]     | ○ | ○ | ○ | ○ |     | ○ | ○ | ○ | ○ |         |
| [CpG Islands][CpG_ref]                | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ |         |

<a name="target_genes_doc"></a>

## 5. Target Genes
### Introduction
The ChIP-Atlas **[Target Genes][tg]** feature predicts genes directly regulated by a given protein, based on binding profiles of all public ChIP-seq data around gene loci.
Target genes are defined as those whose transcription start sites (TSSs) overlap with peak-call intervals of the queried protein within a window of ± *N* kb (*N* = 1, 5, or 10).


### Methods

1. **Peak-call data**

   BED4-formatted peak-call data for each SRX generated in [Section 2](#colocalization_doc) were used
   (MACS2 *Q*-value < 1e-05; antigen class = ‘TFs and others’).

2. **Preparation of TSS library**

   Locations of TSSs and corresponding gene symbols were obtained from **refFlat** files
   distributed via the [UCSC FTP site][UCSC_FTP].
   Only protein-coding genes were used for this analysis.

3. **Preparation of STRING library**

   Protein–gene interaction data (`protein.actions.v10.txt.gz`) were downloaded from the [STRING][STRING] database.
   Protein identifiers were converted to gene symbols using `protein.aliases.v10.txt.gz` from the same source.

4. **Processing**

  - The `bedtools window` command ([bedtools][bedtools], ver 2.17.0) was used to identify genes whose TSSs overlapped with peak-call intervals within windows of ± 1 kb, ± 5 kb, or ± 10 kb, using the `-w` option
  (`-w 1000`, `-w 5000`, or `-w 10000`, respectively).
  - Peak-call data derived from the same antigen were aggregated.
  - MACS2 scores (−10 × log<sub>10</sub>[MACS2 *Q*-value]) were visualized as heatmap colors
    (MACS2 score = 0, 500, 1000 → blue, green, red).
  - If multiple peaks from a single SRX overlapped the same gene, the highest MACS2 score was selected.
  - The **Average** column at the far left of the result table represents the mean MACS2 score for each gene.
  - The **STRING** column at the far right represents STRING interaction scores between the protein and the target gene.
  - Protein–gene interactions were extracted from `protein.actions.v10.txt.gz` when all of the following conditions were satisfied:

      - Column 1 (`item_id_a`) == query antigen
      - Column 2 (`item_id_b`) == target gene
      - Column 3 (`mode`) == `"expression"`
      - Column 5 (`a_is_acting`) == `"1"`


<a name="colocalization_doc"></a>

## 6. Colocalization
### Introduction
Many TFs form complexes that cooperatively regulate gene expression (e.g., Pou5f1, Nanog, and Sox2 in mouse ES cells). Such TFs often exhibit highly similar ChIP-seq binding profiles across the genome.

The ChIP-Atlas **[Colocalization][colo]** feature predicts potential co-association partners of a given TF by evaluating similarities among all public ChIP-seq datasets using a dedicated algorithm termed **CoLo**.


### Algorithms
BED4-formatted peak-call data generated in [Section 2](#colocalization_doc) were analyzed to assess pairwise similarities among experiments within the same cell-type class.

**CoLo** has two main advantages:

- (**a**) Compensation for biases arising from differences in experimental conditions
- (**b**) Adjustment for differences in peak numbers and genomic distributions intrinsic to individual TFs

To achieve (**a**), MACS2 scores within each BED4 file were fitted to a Gaussian distribution and classified into three binding-level groups:

- **H** (High binding): Z-score > 0.5
- **M** (Middle binding): −0.5 ≤ Z-score ≤ 0.5
- **L** (Low binding): Z-score < −0.5

These groups are treated as independent strata when evaluating similarity (**b**).

For two SRXs (SRX<sub>*1*</sub> and SRX<sub>*2*</sub>), CoLo evaluates similarity across all nine combinations:
```text
[H / M / L of SRX_1] × [H / M / L of SRX_2]
```
Each combination yields a Boolean result (similar or not), resulting in a total of nine Boolean similarity indicators.

---

### Methods

1. **Peak-call data**: Same as **Section 5.1**.

2. **STRING library**: Same as **Section 5.3**.

3. **Similarity scoring**:
   Similarity scores were calculated by multiplying the binding-level weights assigned to each combination:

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

   If multiple H/M/L combinations were observed between SRX<sub>*1*</sub> and SRX<sub>*2*</sub>, the highest score was adopted.

   - Scores from 1 to 9 are visualized using a color gradient from blue to green to red.
   - If all nine combinations were false, the result is shown in gray.
   - The **Average** column at the far left represents the mean CoLo score for each protein.
   - The **STRING** column at the far right represents STRING protein–protein interaction scores.

    - Protein–protein interactions were extracted from `protein.actions.v10.txt.gz` when all of the following conditions were satisfied:

      - Column 1 (`item_id_a`) == query antigen
      - Column 2 (`item_id_b`) == co-association partner
      - Column 3 (`mode`) == `"binding"`


<a name="enrichment_analysis_doc"></a>

## 7. Enrichment Analysis

### Introduction
ChIP-Atlas **[Enrichment Analysis][ea]** accepts users’ data in the following formats:

- **Genomic regions (BED)** to search features enriched to the regions
- **Gene list (gene symbols or IDs)** to search features enriched to the genes
- **Gene count table (CSV or TSV)** to search features showing concordant differences between two biological states

In addition, the following analyses are possible by specifying the data for comparison on the
[submission form][ea] of **Enrichment Analysis**:

| Data in panel 4 | Data in panel 5 | Aims and analyses |
|-----------------|-----------------|------------------|
| BED | Random permutation | Features overlapping with BED intervals more often than by chance |
| BED | BED | Features differentially overlapping between the two sets of BED intervals |
| Gene list | RefSeq coding genes | Features overlapping with genes more often than other RefSeq genes |
| Gene list | Gene list | Features differentially overlapping between the two sets of gene lists |
| Gene count table | Not required | Features showing concordant differences between two biological states |


### Requirements and acceptable data

#### Reference peak-call data (panels **1–3**)
Reference peak-call data specified in the upper panels (**1** to **3**) of the
[submission form][Enrichment_Analysis_submission] consist of comprehensive peak-call data
described in **Section 4**.

The result will be returned more quickly if antigen classes and cell-type classes are specified.

#### Genomic regions (BED; panels **4–5**)
Submitted BED files must follow the [UCSC BED format][UCSC_BED] and minimally contain three
tab-delimited columns describing chromosome, start, and end positions:
> Header lines and columns beyond column 3 may be included but are ignored.

```html
chr1<tab>1435385<tab>1436458
chrX<tab>4634643<tab>4635798
```

Only BED files using the following genome assemblies are supported. BED files in any other genome assemblies **MUST** be converted using the
[UCSC liftOver tool][liftOver] prior to submission.

  - `hg38`, `hg19` (*H. sapiens*)
  - `mm10`, `mm9` (*M. musculus*)
  - `rn6` (*R. norvegicus*)
  - `dm6`, `dm3` (*D. melanogaster*)
  - `ce11`, `ce10` (*C. elegans*)
  - `sacCer3` (*S. cerevisiae*)

#### Gene list (panels **4–5**)
Gene lists may be provided using official gene symbols or supported identifiers.

If gene lists are described using other formats, batch conversion tools such as
[DAVID][DAVID] should be used to convert them into official gene symbols or supported IDs.

- Official gene symbols must follow standardized nomenclatures:

  - [HGNC][HGNC] (*H. sapiens*)
  - [MGI][MGI] (*M. musculus*)
  - [RGD][RGD] (*R. norvegicus*)
  - [FlyBase][FlyBase] (*D. melanogaster*)
  - [WormBase][WormBase] (*C. elegans*)
  - [SGD][SGD] (*S. cerevisiae*)

  Examples: `OCT3/4 → POU5F1`, `p53 → TP53`

- In addition to official gene symbols, the following identifiers are also acceptable:
  - Ensembl IDs (e.g., ENSG00000204531)
  - UniProt IDs (e.g., Q01860)
  - RefSeq IDs (e.g., NM_002701)

#### Gene count table (panel **4**)
An **integer-valued** gene count table obtained from RNA-seq experiments (CSV or TSV) with a header is required.

- The first column of the table contains gene identifiers.
- Remaining columns represent samples; sample names must include replicate numbers
  appended with an underscore (e.g., `wt_1`, `wt_2`).

  Example (CSV):
    ```text
    Gene ID,treated_1,treated_2,treated_3,untreated_1,untreated_2,untreated_3
    DDX11L1,8,7,5,12,8,13
    WASH7P,1512,985,1236,2342,1600,2075
    FAM138A,0,0,0,0,0,3
    OR4F5,0,0,0,0,0,0
    LOC100996442,279,208,234,402,285,370
    :
    ```

### Methods

#### A. Genomic regions and gene lists

1. **Conversion to BED format**

   Submitted data are converted to BED format depending on the data type:

   - **BED**

     Submitted BED files are used directly for downstream processing.
     If *Random permutation* is selected, BED intervals are randomly permuted across
     chromosomes using `bedtools shuffle`
     ([bedtools][bedtools]; ver 2.17.0).

   - **Gene list**

     Unique TSSs of submitted genes are defined using
     `xxxCanonical.txt.gz` libraries distributed from the
     [UCSC FTP site][UCSC_FTP], where `xxx` denotes:

     - `known` (*H. sapiens* and *M. musculus*)
     - `flyBase` (*D. melanogaster*)
     - `sanger` (*C. elegans*)
     - `sgd` (*S. cerevisiae*)

     Unique TSSs of *Rattus norvegicus* genes are defined using gene lists distributed
     by [RGD][RGD_geneList].

     TSS coordinates are converted to BED format with widths specified by the
     *Distance range from TSS* parameter on the submission form.
     When *RefSeq coding genes* are selected as background, RefSeq coding genes
     excluding submitted genes are processed in the same manner.

2. **Overlap counting**

   Overlaps between BED intervals derived from panels **4–5** and reference peak-call data
   specified in panels **1–3** are counted using `bedtools intersect`
   ([bedtools][bedtools]; ver 2.23.0).

3. **Statistical testing**

   Two-tailed Fisher’s exact probability tests are performed
   (see [example][insilicoChIPsample]).

   The null hypothesis assumes that the proportion of reference peaks overlapping
   submitted data in panel **4** is equal to that overlapping data in panel **5**.

   *Q*-values are calculated using the Benjamini–Hochberg procedure.

4. **Fold enrichment**

   Fold enrichment is calculated as:

   ```text
   Fold enrichment = Column 6 / Column 7
   ```

   If the ratio exceeds 1, the feature is considered preferentially associated
   with the data in panel **4**.


#### B. Gene count table

1. Upon receiving a two-group integer-valued gene count table, log<sub>2</sub> fold changes (log<sub>2</sub>FC) for all genes between the two experimental groups are estimated using the **DESeq2** package in R.
2. Gene identifiers provided in column 1 as Ensembl, UniProt, or RefSeq IDs are mapped to official gene symbols, and duplicate symbols are merged by summing their counts.
3. For each ChIP-seq, ATAC-seq, DNase-seq, or Bisulfite-seq experiment, overlaps between peak regions and gene loci within the user-defined TSS window are assessed, thereby constructing experiment-specific **target gene sets**.
4. In accordance with the original [PAGE framework][PAGE_ref], *Z*-scores are calculated as:

   ```text
   Z = (S_m − μ) × √m / δ
   ```

   where *μ* and *δ* represent the mean and standard deviation of genome-wide log<sub>2</sub>FC
   values, respectively, and S<sub>*m*</sub> denotes the mean log<sub>2</sub>FC of a target
   gene set of size *m*.

   Two-tailed *P*-values are derived from the *Z*-scores, followed by multiple-testing
   correction using the Benjamini–Hochberg procedure to obtain *Q*-values.


### API of Enrichment Analysis
An API is available to perform Enrichment Analysis programmatically.
Please see [here][API_EA] for details.

---

<a name="diff_analysis_doc"></a>

## 8. Diff Analysis

### Introduction
ChIP-Atlas **[Diff Analysis][da]** is a feature identifies differential peak regions (DPRs) or differentially methylated regions (DMRs) from two sets of queried ChIP/ATAC/DNase-seq or Bisulfite-seq data, respectively.

### Requirements and acceptable data

#### Experiment type (panel **1**)
- **ChIP/ATAC/DNase-seq**: Detection of DPRs
- **Bisulfite-seq**: Detection of DMRs

#### Experiment IDs (panels **2–3**)
Accepted identifiers include:

- Experiment IDs from [NCBI][NCBI], [ENA][ENA], or [DDBJ][DDBJ]
  (e.g., `SRX18419259`, `ERX1103210`, `DRX335588`)
- GEO accessions from [NCBI GEO][GEO]
  (e.g., `GSM6765200`)
- Publicly accessible URLs are pointing to user-hosted datasets

##### URL format for ChIP/ATAC/DNase-seq
Each line must include:
- BigWig file (integer-valued read coverage)
- BED file (peak-call data)
- Total number of mapped reads

Example (hg38):

```text
https://chip-atlas.dbcls.jp/data/manual/examples/sample_A1.bw	https://chip-atlas.dbcls.jp/data/manual/examples/sample_A1.bed	205201674
https://chip-atlas.dbcls.jp/data/manual/examples/sample_A2.bw	https://chip-atlas.dbcls.jp/data/manual/examples/sample_A2.bed	208332830
```

##### URL format for Bisulfite-seq
BigWig files describing methylation rates (0–1):

```text
https://chip-atlas.dbcls.jp/data/manual/examples/sample_A3.bw
```

The **Dataset Search** tool is useful for finding experiment IDs of interest.

### Methods

#### Detection of differential peak regions (DPRs)

1. BigWig and BED files recorded in ChIP-Atlas are identified based on submitted IDs.
2. BigWig files are converted to bedGraph format.
3. Raw read coverage is reconstructed using total mapped read counts.
4. The genome is segmented based on peak regions from the query datasets.
5. Read counts are aggregated into an *m × n* matrix (*m*: regions, *n*: experiments).
6. Differential analysis is performed using the **edgeR** package in R.
7. Results are summarized in BED format containing genomic coordinates and statistics.

This approach is conceptually related to **DiffBind** but does not require BAM files.


#### Detection of differentially methylated regions (DMRs)

1. BigWig methylation data are converted to bedGraph format.
2. Methylation levels are aggregated using `metilene_input.pl`
   from the **metilene** package ([PMID: 26631489][PMID_26631489]).
3. DMRs are detected using the `metilene` command with default parameters.
4. Results are reported in BED format with statistical annotations.


#### Output files
Results are returned as a ZIP archive containing:

- `.igv.xml`: IGV session file
- `.log`: Analysis log
- `.bed`: DPRs or DMRs in BED9 format
- `.igv.bed`: BED9 + GFF3 format for IGV visualization


### API of Diff Analysis
An API is available for programmatic execution.
See [here][API_DA] for details.

<a name="experiment_comparative_profile_doc"></a>

## 9. Experiment Comparative Profile

Experiment Comparative Profile is an experiment-level quality-control panel located at the bottom of each detailed experiment page (e.g., https://chip-atlas.org/view?id=SRX018625). This panel provides quantitative quality metrics for individual experiments by contextualizing each dataset relative to all other experiments of the same assay type. The panel consists of two components: **Read and Peak Distribution** and **Correlation-Based Clustering**.

### Read and Peak Distribution
For each experiment type, sequencing read counts and the number of detected peaks were summarized across all experiments.
For ChIP-seq experiments, datasets were further subcategorized by antigen class, including histone marks, TFs and others, RNA polymerase, and input controls.

For ChIP-seq, ATAC-seq, and DNase-seq experiments, peak counts were calculated using peaks with MACS2 scores < 50.
For Bisulfite-seq experiments, “peaks” corresponded to hypermethylated regions identified using **[MethPipe][methpipe]**.

These distributions were visualized as violin plots overlaid with box plots. The position of each individual experiment within its corresponding distribution is indicated by an orange horizontal line, allowing users to assess sequencing depth and signal yield in a cohort-level context.

### Correlation-Based Clustering
For experiments sharing the same biological context—defined by the same genome assembly and cell type, as well as the same antigen in the case of ChIP-seq—pairwise Pearson correlations of BigWig signal profiles were computed and visualized using **[deepTools][deeptools]**.

Briefly, BigWig files were segmented into 10-kb genomic windows, and signal intensities were summarized across bins using the `multiBigwigSummary` subcommand, for example:

```bash
multiBigwigSummary bins -b srx1.bw srx2.bw srx3.bw -o results.npz
```

The resulting matrix was subsequently used as input for `plotCorrelation` to calculate correlation coefficients, generate heatmaps, and perform hierarchical clustering, for example:

```bash
plotCorrelation -in results.npz -c pearson -p heatmap -o plot.png --outFileCorMatrix
```

Within the heatmap, arrowheads indicate the selected experiment, and their colors represent the median correlation coefficient with other experiments belonging to the same cluster.


<a name="downloads_doc"></a>

## 10. Downloads
### Data for each SRX
All ChIP-seq, ATAC-seq, DNase-seq, and Bisulfite-seq experiments recorded in ChIP-Atlas
are described in **experimentList.tab**
([Download][experimentList], [Table schema](#experimentList_schema)).


#### BigWig (Download URL)

- **ChIP-seq, ATAC-seq, and DNase-seq**
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bw/[Experimental_ID].bw
    ```

- **Bisulfite-seq**
  - Methylation rate:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/methyl/[Experimental_ID].methyl.bw
    ```
  - Coverage:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/cover/[Experimental_ID].cover.bw
    ```

- **Example**
  - ChIP-seq:
    ```
    https://chip-atlas.dbcls.jp/data/hg19/eachData/bw/SRX097088.bw
    ```
  - Bisulfite-seq (Methylation rate):
    ```
    https://chip-atlas.dbcls.jp/data/hg38/eachData/bs/methyl/SRX1651655.methyl.bw
    ```


#### Peak-call (BED) (Download URL)

- **ChIP-seq, ATAC-seq, and DNase-seq**
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bed[Threshold]/[Experimental_ID].[Threshold].bed
    ```
    >**Threshold** = 05, 10, or 20

- **Bisulfite-seq**
  - Hypo MR:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hmr/Bed/[Experimental_ID].hmr.bed
    ```
  - Partial MR:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/pmd/Bed/[Experimental_ID].pmd.bed
    ```
  - Hyper MR:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hypermr/Bed/[Experimental_ID].hypermr.bed
    ```

- **Example**
  - ChIP-seq:
    > Peak-call data of SRX097088 with MACS2 *Q*-value < 1E-05.
    ```
    https://chip-atlas.dbcls.jp/data/hg19/eachData/bed05/SRX097088.05.bed
    ```
  - Bisulfite-seq (Hypo MR):
    > Hypo-methylated region data of SRX1651655.
    ```
    https://chip-atlas.dbcls.jp/data/hg19/eachData/bs/hmr/Bed/SRX1651655.hmr.bed
    ```


#### Peak-call (BigBed) (Download URL)

- **ChIP-seq, ATAC-seq, and DNase-seq**
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bb[Threshold]/[Experimental_ID].[Threshold].bb
    ```
    >**Threshold** = 05, 10, or 20

- **Bisulfite-seq**
  - Hypo MR:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hmr/BigBed/[Experimental_ID].hmr.bb
    ```
  - Partial MR:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/pmd/BigBed/[Experimental_ID].pmd.bb
    ```
  - Hyper MR:
    ```
    https://chip-atlas.dbcls.jp/data/[Genome]/eachData/bs/hypermr/BigBed/[Experimental_ID].hypermr.bb
    ```

- **Example**
  - ChIP-seq:
    > Peak-call data of SRX097088 with MACS2 *Q*-value < 1E-05.
    ```
    https://chip-atlas.dbcls.jp/data/hg19/eachData/bb05/SRX097088.05.bb
    ```
  - Bisulfite-seq (Hypo MR):
    > Hypo-methylated region data of SRX1651655.
    ```
    https://chip-atlas.dbcls.jp/data/hg19/eachData/bs/hmr/BigBed/SRX1651655.hmr.bb
    ```

<br />
<a name="peak_browser_url"></a>


### Assembled Peak-call data used in “Peak Browser”

**Download URL**
```
https://chip-atlas.dbcls.jp/data/[Genome]/assembled/[File_name].bed
```
>Available **Genome** and **File_name** are listed in **fileList.tab**
([Download][fileList], [Table schema](#fileList_schema))

**Example**
>All peak-call data of GATA2 in all cell types with *Q*-value < 1E-05.
```
https://chip-atlas.dbcls.jp/data/hg19/assembled/Oth.ALL.05.GATA2.AllCell.bed
```


>**Note**
>
>As the assembled peak-call data used in “Peak Browser” are extremely large, we recommend downloading the lighter versions of all peak-call data (see below) and joining SRXs with sample metadata described in **experimentList.tab** on a command-line interface.


### Lighter version of all peak-call data

| Genome | Q < 1E-05 | Q < 1E-10 | Q < 1E-20 | Q < 1E-50 | WGBS |
|------|-----------|-----------|-----------|-----------|------|
| hg38 | [<u>⬇︎</u>][hh05] | [<u>⬇︎</u>][hh10] | [<u>⬇︎</u>][hh20] | [<u>⬇︎</u>][hh50] | [<u>⬇︎</u>][hhbs] |
| hg19 | [<u>⬇︎</u>][hg05] | [<u>⬇︎</u>][hg10] | [<u>⬇︎</u>][hg20] | [<u>⬇︎</u>][hg50] | [<u>⬇︎</u>][hgbs] |
| mm10 | [<u>⬇︎</u>][mn05] | [<u>⬇︎</u>][mn10] | [<u>⬇︎</u>][mn20] | [<u>⬇︎</u>][mn50] | [<u>⬇︎</u>][mnbs] |
| mm9  | [<u>⬇︎</u>][mm05] | [<u>⬇︎</u>][mm10] | [<u>⬇︎</u>][mm20] | [<u>⬇︎</u>][mm50] | [<u>⬇︎</u>][mmbs] |
| rn6  | [<u>⬇︎</u>][rn05] | [<u>⬇︎</u>][rn10] | [<u>⬇︎</u>][rn20] | [<u>⬇︎</u>][rn50] | [<u>⬇︎</u>][rnbs] |
| dm6  | [<u>⬇︎</u>][dn05] | [<u>⬇︎</u>][dn10] | [<u>⬇︎</u>][dn20] | [<u>⬇︎</u>][dn50] | [<u>⬇︎</u>][dnbs] |
| dm3  | [<u>⬇︎</u>][dm05] | [<u>⬇︎</u>][dm10] | [<u>⬇︎</u>][dm20] | [<u>⬇︎</u>][dm50] | [<u>⬇︎</u>][dmbs] |
| ce11 | [<u>⬇︎</u>][cf05] | [<u>⬇︎</u>][cf10] | [<u>⬇︎</u>][cf20] | [<u>⬇︎</u>][cf50] | [<u>⬇︎</u>][cfbs] |
| ce10 | [<u>⬇︎</u>][ce05] | [<u>⬇︎</u>][ce10] | [<u>⬇︎</u>][ce20] | [<u>⬇︎</u>][ce50] | [<u>⬇︎</u>][cebs] |
| sacCer3 | [<u>⬇︎</u>][sc05] | [<u>⬇︎</u>][sc10] | [<u>⬇︎</u>][sc20] | [<u>⬇︎</u>][sc50] | [<u>⬇︎</u>][scbs] |

>*Q*: MACS2 *Q*-value thresholds

### Table schema of the lighter version of all peak-call data

| Column | Description | Example |
|--------|-------------|---------|
| Column 1 | Chromosome | chr12 |
| Column 2 | Begin | 1234 |
| Column 3 | End | 5678 |
| Column 4 | SRX | SRX344646 |
| Column 5 | -10 × log<sub>10</sub>(MACS2 *Q*-value) | 345 |


### Analyzed data used in “Target Genes”

**Download URL**
```
https://chip-atlas.dbcls.jp/data/[Genome]/target/[Protein].[Distance].tsv
```

>**Protein** is listed in **analysisList.tab**
([Download][analysisList], [Table schema](#analysisList_schema))

>**Distance** = 1, 5, or 10 [kb from TSS])

**Example**
```
https://chip-atlas.dbcls.jp/data/hg19/target/POU5F1.5.tsv
```


### Analyzed data used in “Colocalization”

**Download URL**
```
https://chip-atlas.dbcls.jp/data/[Genome]/colo/[Protein].[Cell_type_class].tsv
```

>**Protein** and **Cell_type_class** are listed in **analysisList.tab** (
[Download][analysisList], [Table schema](#analysisList_schema))

**Example**
```
https://chip-atlas.dbcls.jp/data/hg19/colo/POU5F1.Pluripotent_stem_cell.tsv
```
>Spaces in cell type class names must be replaced with underscores.


### Tables summarizing metadata and files
<a name="experimentList_schema"></a>

#### experimentList.tab
All experiments recorded in ChIP-Atlas.

| Column | Description | Example |
|-------|-------------|---------|
| 1 | Experimental ID | SRX097088 |
| 2 | Genome assembly | hg19 |
| 3 | Track type class | TFs and others |
| 4 | Track type | GATA2 |
| 5 | Cell type class | Blood |
| 6 | Cell type | K-562 |
| 7 | Cell type description | Primary Tissue=Blood\|Tissue Diagnosis=Leukemia |
| 8 | Processing logs (ChIP/ATAC/DNase-seq) | 30180878,82.3,42.1,6691 |
| 8 | Processing logs (Bisulfite-seq) | 132179672,88.1,3.4,311292 |
| 9 | Title | GSM722415: GATA2 K562 |
| 10- | Metadata | source_name=GATA2 ChIP-seq K562 |


<a name="fileList_schema"></a>
#### fileList.tab
All assembled peak-call data used in Peak Browser.

| Column | Description | Example |
|-------|-------------|---------|
| 1 | File name | Oth.ALL.05.GATA2.AllCell |
| 2 | Genome assembly | hg19 |
| 3 | Track type class | TFs and others |
| 4 | Track type | GATA2 |
| 5 | Cell type class | All cell types |
| 6 | Cell type | - |
| 7 | Threshold | 05 |
| 8 | Experimental IDs included | SRX070877,SRX150427,... |


<a name="analysisList_schema"></a>
#### analysisList.tab

| Column | Description | Example |
|-------|-------------|---------|
| 1 | Antigen | POU5F1 |
| 2 | Cell type class in Colocalization | Epidermis, Pluripotent stem cell |
| 3 | Recorded in Target Genes | + |
| 4 | Genome assembly | hg19 |


<a name="antigenList_schema"></a>
#### antigenList.tab

| Column | Description | Example |
|-------|-------------|---------|
| 1 | Genome assembly | hg19 |
| 2 | Track type class | TFs and others |
| 3 | Track type | POU5F1 |
| 4 | Number of experiments | 24 |
| 5 | Experimental IDs included | SRX011571,... |

<!-- ![][antigenNumber] -->

<a name="celltypeList_schema"></a>
#### celltypeList.tab

| Column | Description | Example |
|-------|-------------|---------|
| 1 | Genome assembly | hg19 |
| 2 | Cell type class | Prostate |
| 3 | Cell type | VCaP |
| 4 | Number of experiments | 185 |
| 5 | Experimental IDs included | SRX020917,... |

<!--
![][cellTypeNumber_ChIP]
![][cellTypeNumber_ATAC]
![][cellTypeNumber_WGBS]
-->

<a name="external_genome_browser"></a>

## 11. External Genome Browser
BigBed and BigWig format files in ChIP-Atlas database are now able to be browsed on UCSC Genome Browser. Use links below to jump to UCSC Genome Browser.

- [genome.ucsc.edu](http://genome.ucsc.edu/cgi-bin/hgHubConnect?hubUrl=http://data.dbcls.jp/~inutano/trackhub/chip-atlas/hub.txt)
- [genome-asia.ucsc.edu (asian mirror)](http://genome-asia.ucsc.edu/cgi-bin/hgHubConnect?hubUrl=http://data.dbcls.jp/~inutano/trackhub/chip-atlas/hub.txt)

Currently track hub feature is only provided based on files for each individual experiment, but we are working on to browse files assembled by antigen and cell types. See [Using UCSC Genome Browser Track Hubs](https://genome.ucsc.edu/goldenpath/help/hgTrackHubHelp.html) for more details.


<!-- Links to files -->
[dataNumber]: https://chip-atlas.dbcls.jp/data/metadata/organism_datatypes.png?raw=true "Data numbers"
[antigenNumber]: https://chip-atlas.dbcls.jp/data/metadata/antigen_class.png?raw=true "Antigen classes"
[cellTypeNumber_ChIP]: https://chip-atlas.dbcls.jp/data/metadata/cell_class_ChIP-Seq.png?raw=true "Cell type classes of ChIP-seq"
[cellTypeNumber_ATAC]: https://chip-atlas.dbcls.jp/data/metadata/cell_class_ATAC-Seq.png?raw=true "Cell type classes of ATAC-seq"
[cellTypeNumber_WGBS]: https://chip-atlas.dbcls.jp/data/metadata/cell_class_Bisulfite-Seq.png?raw=true "Cell type classes of Bisulfite-seq"
[ag_attributes]: https://chip-atlas.dbcls.jp/data/metadata/ag_attributes.txt
[ct_attributes]: https://chip-atlas.dbcls.jp/data/metadata/ct_attributes.txt
[antigenList]: https://chip-atlas.dbcls.jp/data/metadata/antigenList.tab
[celltypeList]: https://chip-atlas.dbcls.jp/data/metadata/celltypeList.tab
[experimentList]: https://chip-atlas.dbcls.jp/data/metadata/experimentList.tab
[fileList]: https://chip-atlas.dbcls.jp/data/metadata/fileList.tab
[analysisList]: https://chip-atlas.dbcls.jp/data/metadata/analysisList.tab

[hg05]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.05.bed.gz
[hg10]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.10.bed.gz
[hg20]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.20.bed.gz
[hg50]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.50.bed.gz
[hgbs]: https://chip-atlas.dbcls.jp/data/hg19/allPeaks_light/allPeaks_light.hg19.bs.bed.gz

[hh05]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.05.bed.gz
[hh10]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.10.bed.gz
[hh20]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.20.bed.gz
[hh50]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.50.bed.gz
[hhbs]: https://chip-atlas.dbcls.jp/data/hg38/allPeaks_light/allPeaks_light.hg38.bs.bed.gz

[mm05]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.05.bed.gz
[mm10]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.10.bed.gz
[mm20]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.20.bed.gz
[mm50]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.50.bed.gz
[mmbs]: https://chip-atlas.dbcls.jp/data/mm9/allPeaks_light/allPeaks_light.mm9.bs.bed.gz

[mn05]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.05.bed.gz
[mn10]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.10.bed.gz
[mn20]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.20.bed.gz
[mn50]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.50.bed.gz
[mnbs]: https://chip-atlas.dbcls.jp/data/mm10/allPeaks_light/allPeaks_light.mm10.bs.bed.gz

[rn05]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.05.bed.gz
[rn10]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.10.bed.gz
[rn20]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.20.bed.gz
[rn50]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.50.bed.gz
[rnbs]: https://chip-atlas.dbcls.jp/data/rn6/allPeaks_light/allPeaks_light.rn6.bs.bed.gz

[dm05]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.05.bed.gz
[dm10]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.10.bed.gz
[dm20]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.20.bed.gz
[dm50]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.50.bed.gz
[dmbs]: https://chip-atlas.dbcls.jp/data/dm3/allPeaks_light/allPeaks_light.dm3.bs.bed.gz

[dn05]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.05.bed.gz
[dn10]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.10.bed.gz
[dn20]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.20.bed.gz
[dn50]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.50.bed.gz
[dnbs]: https://chip-atlas.dbcls.jp/data/dm6/allPeaks_light/allPeaks_light.dm6.bs.bed.gz

[ce05]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.05.bed.gz
[ce10]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.10.bed.gz
[ce20]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.20.bed.gz
[ce50]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.50.bed.gz
[cebs]: https://chip-atlas.dbcls.jp/data/ce10/allPeaks_light/allPeaks_light.ce10.bs.bed.gz

[cf05]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.05.bed.gz
[cf10]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.10.bed.gz
[cf20]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.20.bed.gz
[cf50]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.50.bed.gz
[cfbs]: https://chip-atlas.dbcls.jp/data/ce11/allPeaks_light/allPeaks_light.ce11.bs.bed.gz

[sc05]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.05.bed.gz
[sc10]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.10.bed.gz
[sc20]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.20.bed.gz
[sc50]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.50.bed.gz
[scbs]: https://chip-atlas.dbcls.jp/data/sacCer3/allPeaks_light/allPeaks_light.sacCer3.bs.bed.gz


<!-- Links to ChIP-atlas pages -->
[pb]: https://chip-atlas.org/peak_browser
[tg]: https://chip-atlas.org/target_genes
[colo]: https://chip-atlas.org/colo
[ea]: https://chip-atlas.org/enrichment_analysis
[da]: https://chip-atlas.org/diff_analysis


<!-- Links to external web sites -->
[NCBI]: http://www.ncbi.nlm.nih.gov/
[DDBJ]: http://www.ddbj.nig.ac.jp/index-e.html
[ENA]: http://www.ebi.ac.uk/ena
[GEO]: https://www.ncbi.nlm.nih.gov/geo/
[SRX]: http://www.ncbi.nlm.nih.gov/books/NBK56913/
[NCBImeta]: http://ftp.ncbi.nlm.nih.gov/sra/reports/Metadata/
[SraToolKit]: http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software
[bowtie2]: http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
[bowtie1]: http://bowtie-bio.sourceforge.net/index.shtml
[samtools]: http://samtools.sourceforge.net
[bedtools]: http://bedtools.readthedocs.org/en/latest/
[IGV]: https://igv.org/doc/desktop/
[UCSCtools]: http://hgdownload.cse.ucsc.edu/admin/exe/
[MACS2]: https://github.com/taoliu/MACS/
[edgeR]: https://bioconductor.org/packages/release/bioc/html/edgeR.html
[DiffBind]: https://bioconductor.org/packages/release/bioc/html/DiffBind.html
[metilene]: http://legacy.bioinf.uni-leipzig.de/Software/metilene/
[PMID_26631489]: https://pubmed.ncbi.nlm.nih.gov/26631489/
[PMID_15702071]: https://pubmed.ncbi.nlm.nih.gov/15702071/
[HGNC]: http://www.genenames.org
[MGI]: http://www.informatics.jax.org
[RGD]: http://rgd.mcw.edu
[RGD_geneList]: ftp://ftp.rgd.mcw.edu/pub/data_release/GENES_RAT.txt
[FlyBase]: http://flybase.org
[WormBase]: https://www.wormbase.org
[SGD]: http://www.yeastgenome.org
[PMID_25877200]: https://pubmed.ncbi.nlm.nih.gov/25877200/
[ATCC]: http://www.atcc.org
[MeSH]: http://www.ncbi.nlm.nih.gov/mesh
[UCSC_FTP]: http://hgdownload.cse.ucsc.edu/goldenPath
[STRING]: http://string-db.org
[STRING_DL]: http://string.embl.de/newstring_cgi/show_download_page.pl
[UCSC_BED]: https://genome.ucsc.edu/FAQ/FAQformat.html#format1
[UCSC_bigWig]: https://genome.ucsc.edu/goldenPath/help/bigWig.html
[UCSC_bedGraph]: https://genome.ucsc.edu/goldenPath/help/bedgraph.html
[liftOver]: https://genome.ucsc.edu/cgi-bin/hgLiftOver
[DAVID]: https://david.ncifcrf.gov
[PAGE_ref]: https://doi.org/10.1186/1471-2105-6-144
[deeptools]: https://deeptools.readthedocs.io/en/latest/
[methpipe]: https://smithlabresearch.org/software/methpipe/

<!-- API links -->
[API_EA]: https://github.com/inutano/chip-atlas/wiki/Perform-Enrichment-Analysis-programmatically
[API_DA]: https://github.com/inutano/chip-atlas/wiki/Perform-Diff-Analysis-Programmatically

<!-- Annotation track references -->
[Hi-C_ref]: https://doi.org/10.1093/nar/gkz1062
[eQTL_ref]: https://doi.org/10.1126/science.aaz1776
[ChromHMM_ref]: https://doi.org/10.1038/nature09906
[FANTOM5_enhancers_ref]: https://doi.org/10.1038/nature12787
[fantabio_ref]: https://doi.org/10.1093/nar/gkae1047
[JASPAR_ref]: https://doi.org/10.1093/nar/gkad1059
[GWAS_ref]: https://doi.org/10.1093/nar/gkac1010
[ClinVar_ref]: https://doi.org/10.1093/nar/gkz972
[Orphanet_ref]: https://doi.org/10.1038/s41431-019-0508-0
[MGI_ref]: https://doi.org/10.1093/nar/gkaa1083
[PhastCons_ref]: https://doi.org/10.1101/gr.3715005
[RepeatMasker_ref]: https://doi.org/10.1186/s13100-015-0041-9
[RNA-seq_ref1]: https://doi.org/10.1093/nar/gkz1062
[RNA-seq_ref2]: https://doi.org/10.1126/science.aaz1776
[RNA-seq_ref3]: https://doi.org/10.1093/nar/gkab971
[RNA-seq_ref4]: https://doi.org/10.1101/gr.159384.113
[Ensembl_ref]: https://doi.org/10.1093/nar/gkac958
[GENECODE_ref]: https://doi.org/10.1093/nar/gkaa1087
[Blacklist_ref]: https://doi.org/10.1038/s41598-019-45839-z
[CpG_ref]: https://genome-source.gi.ucsc.edu/gitlist/kent.git/tree/master/src/utils/cpgIslandExt/


