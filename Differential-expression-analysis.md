# Differential expression analysis

Differential expression analysis is a process that takes the normalized read count data and performs statistical analysis to discover quantitative changes in expression levels between experimental groups. In this project we conduct the differences in the expression of different genes between cultures in different conditions: chemostat and bioleaching. 
For this analysis R packages and DESeq2 library were used. I ran R in UPPMAX, the steps which conducted the analysis and created the differential expression plots is scripted and found here. 

## Results 

![Figure 1](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/DEseq_plot.png)
![Figure 2](https://github.com/MaryamDost/GenomeAnalysis/blob/main/imagesAndpdfs/pca.png)

## Lab-manual Questions

- If your expression results differ from those in the published article, why could it be?

Any steps in this project could cause a difference in the results. In this project, not all steps were followed in paper (eg annotation refinement) and in each step different programs and parameters were used to obtain approximated results.

If we consider mapping steps, the difference may be due to mapping ambiguity (see mapping), which means the read matches in different regions. The difference in results would than be due to the softwares choosing to keep different matches. 

- How do the different samples and replicates cluster together?

PCA plot shows different samples and replicates clustering together.  Between the two culture conditions there is 87% difference and they are clustered together along the x-axis, The y axis visualizes the differences between biological replicates, a 8% of the total variance.

- What effect and implications has the p-value selection in the expression results?

For example, if we use a p-value of 0.05, 5% of the tests will hold a significant p-value which is obtained by chance. Since differential expression in 2525 genes are tested simultaneously, about 125 of these tests would be false positives.

- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

q-value provides a means to control the positive false discovery rate (pFDR). In this project, the p-values are corrected using the FDR method. This will minimize the number of false positives; thus, the p-value is the one that should be used to determine the statistical significance of the results.

- Do you need a normalization step? What would you normalize against? Does DESeq do it?

Normalization is necessary to make accurate comparisons of gene expression between samples. The DESeq2 package is designed for normalization and makes use of empirical Bayes techniques to estimate priors for log fold.

DESeq corrects for library size by normalizing the total number of reads so it is the same for all the samples. In this project we are working with 2 sample of one condition and 3 sample of the other condition, which in total is only 5 samples. Normalization with help us by making the counts for each gene comparable between samples 

- What would you do to increase the statistical power of your expression analysis?

We could increase sample size or sequencing depth to increase statistical power. In our case both ways will have a significant change but if the sequencing depth reaches 20 million read then increasing the sample size will be more significant. 
