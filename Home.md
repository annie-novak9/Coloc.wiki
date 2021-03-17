# Overview
The vast majority of common diseases are not caused by a mutation in a single gene (i.e., following a Mendelian model) but rather by several genetic variants or single nucleotide polymorphisms (SNPs) and each one can have a varying effect on phenotype. We use Genome-wide association studies (GWAS) to identify which SNPs are highly associated with a complex disease trait. It’s important to note that association doesn’t imply causation. One reason we can’t make this assumption is due to linkage disequilibrium (LD), when a group of neighboring genetic variants are highly correlated to each other likely because they are inherited together during recombination. Often, a group of SNPs in LD can all appear significant in a GWAS, but only one SNP is likely the causal variant. In addition, over 90% of significant GWAS variants occur in non-coding regions. This suggests that genetic variants are influencing disease traits indirectly through gene regulatory changes. By identifying the target genes of genetic variants, we can start to uncover the biological mechanism of a disease trait. However, associated loci found by GWAS can contain multiple genes, making it difficult to find associations between genetic variants and causal genes (Cano-Gamez et al., 2020).  

One way to find the target genes of non-coding genetic variants is to integrate GWAS data with expression quantitative trait loci (eQTL) data. eQTL mapping finds associations between genetic variants and gene expression levels, which act as a measurable phenotype. Essentially, eQTLs help link genotype with phenotype. By finding colocalized eQTL and GWAS signals at the same locus, we can discover what genetic variant affects gene expression changes that may be contributing to a disease trait, creating a stronger foundation for causality. There are typically three possible explanations for overlapping signals: two independent, causal SNPs in LD, a SNP that effects the complex trait through gene regulation which implies causality, or a causal SNP that independently effects the trait and gene expression. However, only visually overlapping eQTL and GWAS signals can lead to false positives because there is an abundance of eQTLs in the human genome, increasing the probability of an overlap occurring simply by chance (Cano-Gamez et al., 2020). Therefore, colocalization tools have been developed to apply statistical tests to determine the probability of colocalization over the null hypothesis.  

This GWAS-pQTL colocalization pipeline provides a stream-lined way to integrate GWAS summary statistics, protein expression (pQTL) data, and LD patterns at loci to input into the colocalization tool COLOC (an R package) for analysis. There are three main steps to this pipeline: building an LD matrix, formatting GWAS summary statistics and pQTL files for COLOC input, and, lastly, using the output from the previous two steps to perform COLOC analysis and produce a formatted output of the results. Using the colocalization results, a user can begin piecing together molecular mechanisms contributing to their complex trait and can identify candidate disease genes for future functional studies.

***

# Goals 
By the end of this semester, this project will produce a pipeline that automates COLOC input and analysis for a user in order to simplify the process. 
* Goals
    - Main project purpose: build a wrapper to incorporate all the relevant scripts in the LD_matrix_build repo
    - Add parameters in the wrapper for the user to specify phenotypes, populations, population sample sizes, and chromosomes 
    - Clean up code, fix hard-coded paths, and rename files 
* Non-goals
    - Don’t worry about incorporating SPrediXcan results 
    - Don’t need to incorporate converting between genomic builds (like between hg38 & hg 19)
    - Don’t need to test COLOC analysis modes ‘p’ and ‘t’, focus on ‘bse’ mode 
    - Don’t worry about the pdf plots output from script 5
    - Unless there’s extra time, we don’t need to incorporate the script that finds significantly colocalized genes 

***
# Proposed Solution
When introduced to this project, we were given the following sitemap for the general approach taken when writing the scripts provided to us for the GWAS-pQTL colocalization pipeline. 

![commented_sitemap](https://user-images.githubusercontent.com/79813488/111405472-89377580-869e-11eb-90c1-c8a48c1fb5e5.PNG)










