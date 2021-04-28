# Map reads on a reference genome
Mapping is a process where the reads are realigned to the reference genome to obtain one or more alignment between each read and the reference genome. The process is illustrated in figure 1.


![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/mapping.png)

figure 1: Illustration of the mapping process. 

**Burrows-Wheeler Alignment tool (BWA)** was used to map the reads to the reference genome. It executes short reads alignment and performs gapped alignment for single-end reads, supports paired-end mapping, generates mapping quality and gives multiple hits if required. BWA has SAM (Sequence Alignment/Map format) as default output alignment format. Here the SAM file was then piped into SAMtools and converted to a BAM file which stores the same data in a compressed, indexed, binary form. A detailed code on how to use and run BWA for the mapping and how to convert and sort the data is found inside the [Code directory](https://github.com/MaryamDost/GenomeAnalysis/blob/main/Code/0204_mappingBWA.sh).
Reference 


https://training.galaxyproject.org/training-material/topics/sequence-analysis/tutorials/mapping/tutorial.html#map-reads-on-a-reference-genome
