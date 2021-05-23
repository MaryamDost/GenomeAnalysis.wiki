
# Synteny comparison
Synteny comparison is a way to visualize synteny block within two sets of chromosomes between genomes that share a common order of homologous genes derived from a common ancestor that are being compared with each other. 

In this step synteny was compared to fined homologous and conserved genes in L. ferriphilum. 
The first genome that was compared belongs to L. ferriphilum strain, ML04, of which a completely assembled genome is available. The second genome belong to Leptospirillum, which is another species of the same genus. Finally, Thermodesulfovibrio yellowstonii was chosen to have a good visualization in differences in amount conserved genes between our L. ferriphilum and these other genomes. 

The pairwise alignment files were created using blast in UPPMAX terminal after loading the required modules. 

`# Load modules`

`module load bioinfo-tools`

`module load blast`

`blastn -query file1.fa -subject file2.fa`

Artemis Comparison Tool (locally) and Circoletto ([online](http://tools.bat.infspire.org/circoletto/)) were used as vitalization tools

## Results

**Figure 1:** ACT synteny plot. The L. ferriphilum is on top and L.ferriphilum ML04 is on the bottom

![Figure ?](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumvsphilumML04act.png)

**Figure 2:** Plot generated with Circoletto. The L. ferriphilum  white and L.ferriphilum ML04 in grey

![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumLM-04.blasted.png) 

**Figure 3:** ACT synteny plot. The L. ferriphilum is on top and L.ferrooxidans C2-3 is on the bottom

![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumvsoxidans_act.png)

**Figure 4:** Plot generated with Circoletto. The L. ferriphilum  white and L.ferrooxidans C2-3 in grey

![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/Oxdans.png)

**Figure 5:** ACT synteny plot. The L. ferriphilum is on top and Thermodesulfovibrio yellowstonii is on the bottom

![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumvstermo_act.png)

**Figure 6:** Plot generated with Circoletto. The L. ferriphilum  white and Thermodesulfovibrio yellowstonii in grey

![Figure ?](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/thermo.blasted.png)


## Lab-manual questions

- How relevant is the output format that you choose?

It is very relevant, as all visualization software require a specific format for its input file. The ACT software used in this project requires tab separated values. 

- How do the resulting hits vary when you change the minimum e-value?

The Expect value (E) is a parameter that describes the number of hits one can "expect" to see by chance not homology when searching a database of a particular size. For a large e-value the biological significance of the synteny observed in the plot is less. The change in the minimum e-value (or the maximum e-value) removes/adds the hits that happens by chance. A low minimum e-value is good but if it is too strict it might also remove some biologically relevant hits. 

How is the alignment score calculated?

While aligning with BLAST when two letters match a positive score is produce and on contrary when two letters do not match a negative score is produced. These scores are summed up over the length of the alignment. For nucleotide alignments, BLAST uses a reward of +2 for aligned pairs of identical letters and a penalty of −3 for each nonidentical.

How important is the number of threads when you blast against a database, or against a particular sequence?


It is important when sequences are extremely long. When allowing a higher number of threads, BLAST will run jobs in parallel, so it will process the job faster and thus reduces the running time of the jobs. However, for shorter sequence the number of treads will not have any significant effect.

