# Data Processing and Annotation

## 1. Data source

Most high-throughput sequencing studies deposit raw data in public repositories such as [NCBI](http://www.ncbi.nlm.nih.gov/), [DDBJ](http://www.ddbj.nig.ac.jp/index-e.html), and [ENA](http://www.ebi.ac.uk/ena). ChIP-Atlas targets experiment accessions beginning with SRX, DRX, or ERX when the metadata satisfy the following criteria:

- `LIBRARY STRATEGY` is `ChIP-Seq`, `ATAC-Seq`, `DNase-Hypersensitivity`, or `Bisulfite-Seq`
- `LIBRARY_SOURCE` is `GENOMIC`
- `taxonomy_name` is one of:
  `Homo sapiens`, `Mus musculus`, `Rattus norvegicus`, `Caenorhabditis elegans`, `Drosophila melanogaster`, `Saccharomyces cerevisiae`
- `INSTRUMENT_MODEL` matches Illumina platforms such as `Illumina`, `NextSeq`, or `HiSeq`

## 2. Primary processing

### Introduction

Raw sequence data are aligned to reference genomes with [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml), then processed into coverage tracks in BigWig format and peak calls in BED format.

### Methods

1. `.sra` files are downloaded and decoded to FASTQ with SRA Toolkit `fastq-dump`.
   Paired-end runs use `--split-files`, and multiple runs within the same SRX are concatenated.
2. FASTQ files are aligned with Bowtie 2 (ver 2.2.2).
   Supported assemblies are:
   - `hg38`, `hg19`
   - `mm10`, `mm9`
   - `rn6`
   - `dm6`, `dm3`
   - `ce11`, `ce10`
   - `sacCer3`
3. SAM files are converted to BAM, sorted, and PCR duplicates are removed with [SAMtools](http://samtools.sourceforge.net).
4. Coverage scores are calculated with [bedtools](http://bedtools.readthedocs.org/en/latest/) `genomeCoverageBed` in RPM units.
5. BedGraph files are converted into BigWig with UCSC `bedGraphToBigWig`.
6. Peak calling is performed with [MACS2](https://github.com/taoliu/MACS/) `callpeak` in BED4 format.
   Thresholds are `1e-05`, `1e-10`, and `1e-20`.
7. BED4 files are converted into BigBed with UCSC `bedToBigBed`.

Genome size parameters used for MACS2:

- `hg38`, `hg19`: `-g hs`
- `mm10`, `mm9`: `-g mm`
- `rn6`: `-g 2.15e9`
- `dm6`, `dm3`: `-g dm`
- `ce11`, `ce10`: `-g ce`
- `sacCer3`: `-g 12100000`

Each BED4 row contains genomic coordinates in columns 1-3 and the MACS2 score in column 4, represented as `-10 x log10(Q-value)`.

## 3. Data Annotation

### Introduction

Experimental materials are manually annotated so users can search datasets by track type and cell type.

### Methods

1. Sample metadata for all SRXs are downloaded from the [NCBI FTP site](http://ftp.ncbi.nlm.nih.gov/sra/reports/Metadata/).
   Antigen and antibody attributes are summarized in [ag_attributes.txt](https://chip-atlas.dbcls.jp/data/metadata/ag_attributes.txt), and cell or tissue attributes are summarized in [ct_attributes.txt](https://chip-atlas.dbcls.jp/data/metadata/ct_attributes.txt).
2. Curators trained in molecular and developmental biology manually assign standardized antigen and cell-type annotations.
   Resulting class and subclass definitions are available in:
   - [antigenList.tab](https://chip-atlas.dbcls.jp/data/metadata/antigenList.tab)
   - [celltypeList.tab](https://chip-atlas.dbcls.jp/data/metadata/celltypeList.tab)
3. Antigen annotation rules:
   - Histone names follow Brno nomenclature (for example, `H3K4me3`, `H3K27ac`)
   - Gene-encoded proteins are standardized to official gene symbols using:
     [HGNC](http://www.genenames.org), [MGI](http://www.informatics.jax.org), [RGD](http://rgd.mcw.edu), [FlyBase](http://flybase.org), [WormBase](https://www.wormbase.org), and [SGD](http://www.yeastgenome.org)
   - Modifications such as phosphorylation are ignored
   - If one antibody recognizes multiple family members, the first in ascending order is chosen
4. Cell-type annotation rules:
   - Human, mouse, and rat samples are classified mainly by tissue of origin
   - ES and iPS cells are classified under `Pluripotent stem cell`
   - Fly samples are classified mainly by cell lines and developmental stages
   - C. elegans samples are classified mainly by developmental stage
   - S. cerevisiae samples are classified by strain
   - Names are standardized using sources such as Yu et al. 2015, [ATCC](http://www.atcc.org), [MeSH](http://www.ncbi.nlm.nih.gov/mesh), and [FlyBase](http://flybase.org)
5. Items that cannot be interpreted are labeled `Uncategorized`.
6. Items with no usable attribute values are labeled `No description`.

## Related Pages

- [Peak Browser](Peak-Browser)
- [Target Genes](Target-Genes)
- [Colocalization](Colocalization)
- [Downloads](Downloads)
