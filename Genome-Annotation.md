To identify genes that are responsible for L. ferriphilum’s characteristic metabolism one must identify the coding regions in the genome and fine out their functions. This is done in a process called structural and functional annotation which was performed here by using Prokka and eggNOG.

**Prokka** is a software tool that annotated genes and identifies coding regions, RNA (i.e., tRNA, rRNA) sequences and features of the annotated sequences in prokaryotic genomes. The code that was used to run for prokka is found in Code directory. More information about prokka and its out puts is found on its manual.

**eggNOG-mapper** is a tool that is used for fast functional annotation. Another functional annotation was also conducted by this tool. It was conducted in its online server using the structural annotation from Prokka (.faa file) as input.

## Lab manual question
- What is the structure of a SAM file, and how does it relate to a BAM file?

SAM stands for the [Sequence Alignment/Map](http://samtools.github.io/hts-specs/SAMv1.pdf), is a file format to store alignment infor-mation of short reads mapped against reference sequences. It usually starts with a header section followed by alignment information as tab separated lines for each read. The header always starts with @ followed by header record type. The alignment line has 11 mandatory fields the provides essential information about the alignment. 

BAM file which stores the same data in a compressed, indexed, binary form and is only readable by computers. 

- What is the structure of vcf and bcf files?

VCF stand for [Variant Call Format](VCFv4.2.pdf (samtools.github.io)) is a text file that was designed for SNPs and short INDELs but works for structural variations. It’s usually stored in a compressed manner. A single ‘fileformat’ field that says with version of VCF is used, is always required as first line in the file. The header line names the 8 fixed, mandatory columns which are #CHROM, POS, ID, REF, ALT, QUAL, FILTER and INFO, and then data lines each containing information about a position in the genome.

BCF which stands for binary variant call format, is the binary version of VCF. It keeps the same information in VCF, while much more efficient to process especially for many samples. The relationship between BCF and VCF is similar to that between BAM and SAM.






