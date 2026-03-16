# Data Processing and Annotation

## 1. Data source

Most high-throughput sequencing studies deposit raw data as Sequence Read Archives (SRAs) in public repositories such as [NCBI][ncbi], [DDBJ][ddbj], and [ENA][ena]. Each experiment is assigned an accession beginning with SRX, DRX, or ERX (hereafter, `SRX` is used as a representative label). To refer to the corresponding `experiment` and `biosample` metadata in XML format from the [NCBI FTP site][ncbi_metadata], ChIP-Atlas targets these accessions when the metadata satisfy the following criteria:

- `LIBRARY STRATEGY` is `ChIP-Seq`, `ATAC-Seq`, `DNase-Hypersensitivity`, or `Bisulfite-Seq`
- `LIBRARY_SOURCE` is `GENOMIC`
- `taxonomy_name` is one of:
  `Homo sapiens`, `Mus musculus`, `Rattus norvegicus`, `Caenorhabditis elegans`, `Drosophila melanogaster`, `Saccharomyces cerevisiae`
- `INSTRUMENT_MODEL` matches Illumina platforms such as `Illumina`, `NextSeq`, or `HiSeq`

## 2. Primary processing

### Introduction

Raw sequence data from the selected SRXs are aligned to reference genomes with [Bowtie 2][bowtie2], then processed into coverage tracks in BigWig format and peak calls in BED format.

### Methods

1. Binarized raw data (`.sra`) are downloaded and decoded to FASTQ with SRA Toolkit `fastq-dump` (ver. 2.3.2-4).
   Paired-end runs use `--split-files`, and multiple runs within the same SRX are concatenated.
2. FASTQ files are aligned with Bowtie 2 (ver. 2.2.2).
   Supported assemblies are:
   - `hg38`, `hg19`
   - `mm10`, `mm9`
   - `rn6`
   - `dm6`, `dm3`
   - `ce11`, `ce10`
   - `sacCer3`
3. SAM files are converted to BAM with [SAMtools][samtools] (ver. 0.1.19; `samtools view`), sorted (`samtools sort`), and PCR duplicates are removed (`samtools rmdup`).
4. Coverage scores are calculated with [bedtools][bedtools] `genomeCoverageBed` (ver. 2.17.0) in RPM units, equivalent to scaling with `1000000 / N`, where `N` is the mapped read count after PCR duplicate removal.
5. BedGraph files are converted into BigWig with [UCSC tools][ucsc_tools] `bedGraphToBigWig` (ver. 4).
6. Peak calling is performed with [MACS2][macs2] `callpeak` (ver. 2.1.0) in BED4 format.
   Thresholds are `1e-05`, `1e-10`, and `1e-20`.
7. BED4 files are converted into BigBed with UCSC `bedToBigBed` (ver. 2.5).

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

Experimental materials are manually annotated so users can search datasets by antigen and cell-type keywords.

### Methods

1. Sample metadata for all SRXs are downloaded from the [NCBI FTP site][ncbi_metadata], including `biosample_set.xml`.
   Antigen and antibody attributes are summarized in [ag_attributes.txt][antigen_attributes], and cell or tissue attributes are summarized in [ct_attributes.txt][celltype_attributes].
2. Curators trained in molecular and developmental biology manually assign standardized antigen and cell-type annotations.
   Resulting class and subclass definitions are available in:
   - [antigenList.tab][antigen_list]
   - [celltypeList.tab][celltype_list]
3. Antigen annotation rules:
   - Histone names follow Brno nomenclature ([PMID: 15702071][brno_nomenclature_reference]) (for example, `H3K4me3`, `H3K27ac`)
   - Gene-encoded proteins are standardized to official gene symbols using:
     [HGNC][hgnc], [MGI][mgi], [RGD][rgd], [FlyBase][flybase], [WormBase][wormbase], and [SGD][sgd]
     (for example, `OCT3/4` becomes `POU5F1`, and `p53` becomes `TP53`)
   - Modifications such as phosphorylation are ignored
     (for example, `phospho-SMAD3` becomes `SMAD3`)
   - If one antibody recognizes multiple family members, the first in ascending order is chosen
     (for example, `Anti-SMAD2/3 antibody` becomes `SMAD2`)
4. Cell-type annotation rules:
   - Human, mouse, and rat samples are classified mainly by tissue of origin
   - ES and iPS cells are classified under `Pluripotent stem cell`
   - Fly samples are classified mainly by cell lines and developmental stages
   - C. elegans samples are classified mainly by developmental stage
   - S. cerevisiae samples are classified by strain
   - Names are standardized using sources such as Yu et al. 2015 ([PMID: 25877200][yu_2015_reference]), [ATCC][atcc], [MeSH][mesh], and [FlyBase][flybase]
     (for example, `MDA-231`, `MDA231`, and `MDAMB231` are standardized to `MDA-MB-231`)
5. Items that cannot be interpreted are labeled `Uncategorized`.
6. Items with no usable attribute values are labeled `No description`.

## Related Pages

- [Peak Browser](Peak-Browser)
- [Target Genes](Target-Genes)
- [Colocalization](Colocalization)
- [Downloads](Downloads)

[ncbi]: http://www.ncbi.nlm.nih.gov/
[ddbj]: http://www.ddbj.nig.ac.jp/index-e.html
[ena]: http://www.ebi.ac.uk/ena
[ncbi_metadata]: http://ftp.ncbi.nlm.nih.gov/sra/reports/Metadata/
[bowtie2]: http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
[samtools]: http://samtools.sourceforge.net
[bedtools]: http://bedtools.readthedocs.org/en/latest/
[ucsc_tools]: http://hgdownload.cse.ucsc.edu/admin/exe/
[macs2]: https://github.com/taoliu/MACS/
[antigen_attributes]: https://chip-atlas.dbcls.jp/data/metadata/ag_attributes.txt
[celltype_attributes]: https://chip-atlas.dbcls.jp/data/metadata/ct_attributes.txt
[antigen_list]: https://chip-atlas.dbcls.jp/data/metadata/antigenList.tab
[celltype_list]: https://chip-atlas.dbcls.jp/data/metadata/celltypeList.tab
[brno_nomenclature_reference]: https://pubmed.ncbi.nlm.nih.gov/15702071/
[hgnc]: http://www.genenames.org
[mgi]: http://www.informatics.jax.org
[rgd]: http://rgd.mcw.edu
[flybase]: http://flybase.org
[wormbase]: https://www.wormbase.org
[sgd]: http://www.yeastgenome.org
[yu_2015_reference]: https://pubmed.ncbi.nlm.nih.gov/25877200/
[atcc]: http://www.atcc.org
[mesh]: http://www.ncbi.nlm.nih.gov/mesh
