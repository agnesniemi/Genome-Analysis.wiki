Welcome to the Genome-Analysis wiki!

PROJECT PLAN



nail down the steps they used in the paper!!

STEPS (BASIC):

1. Reads preprocessing: trimming + quality check (before and after)
    a) filtering out adapter sequences and low quality bases (usually ends)
    b) using FastQC
    c) should already be trimmed, but otherwise use Trimmomatic
2. Metagenome assembly
    a) assemble reads into contigs
    b) challenging due to multiple related species genomes?
    c) using Spades?
3. Binning
    a) sorting the findings into "bins", with one genome in each
    b) using Metabat
4. Quality check of assembly and bins
    a) with CheckM
5. Basic phylogenetic placement of bins (Taxonomic ID)
6. Functional annotation
7. Analysis of activity (expression levels) of different bins

STEPS (EXTRA):

8. Abundance of different organisms/genomes
9. Refine Taxonomic ID of assembled genomes
10. Metabolic pathway reconstruction for chosen bins
11. Analysis of expression data of chosen gene groups (i.e. respiratory genes, genes involved in carbohydrate metabolism, etc)
12. Comparisons across bins (pathways, expression of certain gene groups, etc)
13. Comparative genomics
14. Ortholog gene clustering of bins

include specifics about data management
