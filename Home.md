# Design Doc

##  Overview

The vast majority of common diseases are not caused by a mutation in a single gene (i.e., following a Mendelian model) but rather by several genetic variants or single nucleotide polymorphisms (SNPs) and each one can have a varying effect on phenotype. We use Genome-wide association studies (GWAS) to identify which SNPs are highly associated with a complex disease trait. It’s important to note that association doesn’t imply causation. One reason we can’t make this assumption is due to linkage disequilibrium (LD), when a group of neighboring genetic variants are highly correlated to each other likely because they are inherited together during recombination. Often, a group of SNPs in LD can all appear significant in a GWAS, but only one SNP is likely the causal variant. In addition, over 90% of significant GWAS variants occur in non-coding regions (Cano-Gamez et al., 2020). This suggests that genetic variants are influencing disease traits indirectly through gene regulatory changes. By identifying the target genes of genetic variants, we can start to uncover the biological mechanism of a disease trait. However, associated loci found by GWAS can contain multiple genes, making it difficult to find associations between genetic variants and causal genes. 

One way to find the target genes of non-coding genetic variants is to integrate GWAS data with expression quantitative trait loci (eQTL) data. eQTL mapping finds associations between genetic variants and gene expression levels, which act as a measurable phenotype. Essentially, eQTLs help link genotype with phenotype. By finding colocalized eQTL and GWAS signals at the same locus, we can discover what genetic variant affects gene expression changes that may be contributing to a disease trait, creating a stronger foundation for causality. There are typically three possible explanations for overlapping signals: two independent, causal SNPs in LD, a SNP that effects the complex trait through gene regulation which implies causality, or a causal SNP that independently effects the trait and gene expression (Cano-Gamez et al., 2020). However, only visually overlapping eQTL and GWAS signals can lead to false positives because there is an abundance of eQTLs in the human genome, increasing the probability of an overlap occurring simply by chance. Therefore, colocalization tools have been developed to apply statistical tests to determine the probability of colocalization over the null hypothesis.  

This GWAS-pQTL colocalization pipeline provides a stream-lined way to prepare GWAS summary statistics, protein expression (pQTL) data, and LD patterns at loci (LD matrices) to input into the colocalization tool COLOC (an R package) for analysis. There are three main steps to this pipeline: building an LD matrix, formatting GWAS summary statistics and pQTL files, and, lastly, using the output from the previous two steps to perform COLOC analysis and produce a formatted output of the results. Using the colocalization results, a user can begin piecing together molecular mechanisms contributing to their complex trait and can identify candidate disease genes for future functional studies.

### References

Cano-Gamez, E., & Trynka, G. (2020). From GWAS to Function: Using Functional Genomics to Identify the Mechanisms Underlying Complex Diseases. Frontiers in genetics, 11, 424. https://doi.org/10.3389/fgene.2020.00424

***

## Context

Although genomics has greatly advanced in the last couple of decades and the amount of genomic data collected continues to grow, there remains a large gap in genomic data for people of non-European descent. In the context of our project, there are tools to produce LD matrices for European genetic data but not for non-European genetic data. However, in order to use COLOC, the user must input LD matrices for the populations they will be analyzing, which may be non-European. To remedy this issue, this pipeline will create LD matrices for any populations input by the user. Therefore, users can easily conduct colocalization analysis without putting in the extra time to figure out how to create LD matrices for the diverse populations they may use. Even more broadly, this pipeline will automate generating properly formatted COLOC input in order to streamline colocalization analysis. 

***

## Goals 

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

## Proposed Solution

When introduced to this project, we were given the following sitemap. It outlines the general approach that was taken when writing the scripts provided to us for this GWAS-pQTL colocalization pipeline. 

![commented_sitemap](https://user-images.githubusercontent.com/79813488/111405472-89377580-869e-11eb-90c1-c8a48c1fb5e5.PNG)

There are three main steps in this pipeline, which are indicated with red brackets in the sitemap above.

1. Building LD matrices
    * Part A
        - First, as input, the user provides expression, SNP annotation, gene annotation, and genotype files
        - Information from these files is then used to output SNPs within 1Mb of the transcriptome start and end sites of the genes
    * Part B
        - The population/s and their dosage vcf files are input
        - The software tool PLINK takes this input to convert the genotype dosage files to a binary format and this outputs bed/bim/fam files 
        - The output from part A and B are then used as input for PLINK to create LD matrices 
2. Formatting COLOC input files
    * For each population, the user inputs frq, GWAS summary statistics, and matrix pQTL files 
    * The information in these input files is then used to create GWAS and pQTL files that are properly formatted for COLOC input 
3. COLOC analysis
    * The output from steps 1 and 2 (LD matrices, GWAS, and pQTL files) are used as input for COLOC analysis 
    * This will then produce a table of values of genes and their p-values 
    * Users can then use the p-values to interpret what genes have colocalized GWAS and pQTL signals

Below the steps are broken down in terms of the scripts provided to us. This flowchart notes the input and output for each script and briefly describes what each script does. 

![workflow_and_legend](https://user-images.githubusercontent.com/79813488/111409137-6019e380-86a4-11eb-8b68-b292e163e5f7.PNG)

### Importance of Tasks
1. Build a wrapper that automates the workflow presented above
2. Add parameters in wrapper that allow the user to specify phenotypes, populations, population sample sizes, and chromosomes
3. If the pipeline is completed ahead of schedule, incorporate the script that uses the COLOC results as input to output the significantly colocalized genes for the user 

***

## Milestones

![milestones](https://user-images.githubusercontent.com/79813488/111410846-7ffed680-86a7-11eb-87e3-de54c2b20de5.PNG)

