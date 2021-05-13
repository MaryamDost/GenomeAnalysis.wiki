# Map reads on a reference genome
Mapping is a process that align reads to the reference genome to obtain one or more alignment between each read and the reference genome. The process is illustrated in figure 1.


![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/mapping.png)

figure 1: Illustration of the mapping process. 

**Burrows-Wheeler Alignment tool (BWA)** was used to map the reads to the reference genome. It executes short reads alignment and performs gapped alignment for single-end reads, supports paired-end mapping, generates mapping quality and gives multiple hits if required. BWA has SAM (Sequence Alignment/Map format) as default output alignment format. Here the SAM file was then piped into SAMtools and converted to a BAM file which stores the same data in a compressed, indexed, binary form. A detailed code on how to use and run BWA for the mapping and how to convert and sort the data is found inside the [Code directory](https://github.com/MaryamDost/GenomeAnalysis/blob/main/Code/0204_mappingBWA.sh).

## Counting Reads – Htseq
HTSeq is a tool associated with python framework to analys high-throughput sequencing data.

Htseq runs one or more files containing the aligned reads in SAM or BAM format against a gff formatted file containing the features of the gene model and counts how many reads overlap each protein coding sequence. It simply calculates the number of mapped reads to each gene.

The package also includes a htseq-count tool for pre-processing RNA-sequencing reads before differential expression analysis. It counts for each gene how many aligned reads overlap its exons. As the script is designed specifically for differential expression analysis, only reads mapping unambiguously to a single gene are counted, whereas reads aligned to multiple positions or overlapping with more than one gene are discarded. 

## Results 
|Sample	|Treatment |Mapped Reads (%)|Total no. genes aligned| High alignment quality genes(%)|Low alignment quality genes |Genes not aligned(%)|
|:------|:---------|:---------------|:----------------------|:-------------------------------|:---------------------------|:-------------------|
|ERR2036629|	Continuous|	99.53|43709513|47.59|44.46|0.21|
|ERR2036630|	Continuous|	99.56|44106931|48.37|45.42|0.21|
|ERR2036631|	Bioleaching|	69.62|31807300|27.51|2.10|14.50|
|ERR2036632|	Bioleaching|	71.96|32680129|27.44|2.34|13.34|
|ERR2036633|	Continuous|	99.73||52.04
|ERR2036629|ERR2036631|
|:---------|-----------|
|![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/ERR2036629_coverage.png)|![ERR2036631](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/ERR2036631.png)|



## Lab manual question
- What is the structure of a SAM file, and how does it relate to a BAM file?

SAM stands for the [Sequence Alignment/Map](http://samtools.github.io/hts-specs/SAMv1.pdf), is a file format to store alignment infor-mation of short reads mapped against reference sequences. It usually starts with a header section followed by alignment information as tab separated lines for each read. The header always starts with @ followed by header record type. The alignment line has 11 mandatory fields the provides essential information about the alignment. 

BAM file which stores the same data in a compressed, indexed, binary form and is only readable by computers. 

- What is the structure of vcf and bcf files?

VCF stand for [Variant Call Format](VCFv4.2.pdf (samtools.github.io)) is a text file that was designed for SNPs and short INDELs but works for structural variations. It’s usually stored in a compressed manner. A single ‘fileformat’ field that says with version of VCF is used, is always required as first line in the file. The header line names the 8 fixed, mandatory columns which are #CHROM, POS, ID, REF, ALT, QUAL, FILTER and INFO, and then data lines each containing information about a position in the genome.

BCF which stands for binary variant call format, is the binary version of VCF. It keeps the same information in VCF, while much more efficient to process especially for many samples. The relationship between BCF and VCF is similar to that between BAM and SAM.

## Reference 


https://training.galaxyproject.org/training-material/topics/sequence-analysis/tutorials/mapping/tutorial.html#map-reads-on-a-reference-genome
