# Genome Assembly - Canu


The Leptospirillum ferriphilum genome were sequenced by using PacBio. The raw long read from the sequencing were given to analyses to regenerate the result represented in the paper. 

A good way to assemble PacBio sequence will be by using Canu because it operates in three phases as its stats on its [documentation](https://canu.readthedocs.io/en/latest/quick-start.html). These phases include correction, trimming and assembly. The correction phase will improve the accuracy of bases in reads and trimming phase will trim reads to removing suspicious regions such as remaining SMRTbell adapter. The two steps are done to improve the quality of the reads. The assembly phase will order the reads into contigs, generate consensus sequences and create graphs of alternate paths. This project is about to assemble a prokaryotic genome from PacBio data, the use of Canu therefore becomes relevant. 

The Canu-assembly produced three different contigs:
|Contig|length|%G~C|
| :--------------------- |:----------------| :-------------|
|tig00000001|2575927|54.2|
|tig00000002|46463|48.2|
|tig00000008|2751|1.2|


