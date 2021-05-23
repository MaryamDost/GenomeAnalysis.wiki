
# Synteny comparison
Synteny comparison is a way to visualize synteny block within two sets of chromosomes between genomes that share a common order of homologous genes derived from a common ancestor that are being compared with each other. 

In this step synteny was compared to fined homologous and conserved genes in L. ferriphilum. 
The first genome that was compared belongs to L. ferriphilum strain, ML04, of which a completely assembled genome is available. The second genome belong to Leptospirillum, which is another species of the same genus. Finally, Thermodesulfovibrio yellowstonii was chosen to have a good visualization in differences in amount conserved genes between our L. ferriphilum and these other genomes. 

The pairwise alignment files were created using blast in UPPMAX terminal after loading the required modules. 

`# Load modules`

`module load bioinfo-tools`

`module load blast`

`blastn -query file1.fa -subject file2.fa`

## Results

![Figure ?](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumvsphilumML04act.png)
 ![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumLM-04.blasted.png) 

![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumvsoxidans_act.png)
![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/Oxdans.png)

![](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/philumvstermo_act.png)
![Figure ?](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/thermo.blasted.png)


