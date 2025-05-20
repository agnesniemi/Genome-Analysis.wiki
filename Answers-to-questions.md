# **Questions for higher grades**
Paper 3:
DO NOT ANSWER: questions 13, 14, 21, 22, 23, 28 in section “to get a 4” and section
“Expression analyses”

Paper 1, 2, 4:
DO NOT ANSWER: Q29 in section “to get a 4” and sections “Binning”, “Binning
evaluation” and “Phylogenetic placement”


## To get a 4:
### Reads quality control
**1. What is the structure of a FASTQ file? How is the quality of the data stored in**
**the FASTQ files and how are paired reads identified?**
A. The FASTQ file is storing sequencing results and is formatted in such a way that each read occupy 3-4 rows of information. The first row is an identifier, the next is the sequence (consisting of A, T, G, C and N). Next is either another row with the identifier (optional) or the scoring comes directly after. The scoring is base wise and is encoded in ASCII format, meaning that there are the same number of characters in the scoring line as in the sequence line, and each character can be translated to a phred-score. Further, paired reads are identified due to their similar identifiers across two different files. In our case these are eg. @SRR4342137.2/1 ... and @SRR4342137.2/2 ... where the 1 or 2 is indicating forward and reverse respectively.


**2. What is read preprocessing?**
A. Reads preprocessing is when we trim away unwanted reads or part of reads due to low quality or adapters. In my case I trimmed away the Illumina adapters from the rna reads and ends where the phred score was less than 3. In addition, a sliding window of 4 bases were used to check the reads, and if the score went below 20 within that window, the read was cut. I choose to only keep reads that ended up being longer than 40 and where both reads in a pair passed these condition. This preprocessiing is performed to obtain higher overall quality of the reads that are going to further analysis. Lower quality reads could cause poor alignments and therefor skew nextcoming analyses.


**3. What parameters are of interest when looking into read quality?**
A. Looking into read quality, there are several parameters of interest. Firstly, the Phred score for each base. Low Phred scores indicate higher probability that the base call is incorrect, while higher scores indicate higher confidence. With these Phred scores, one can see trends either looking at per base quality score, which can tell if certain regions seem to have lower confidence, typically around the ends. Or one can look at the average sequence score for all sequences to get an overall view of if the reads are of quality. One can also look at GC content, and if they are at unexpected levels, there might be contamination. Moreover, one can look at the adapter content to see of the adapters need to be trimmed, or the N content to get further information about the quality of the base calling. In addition, the level of duplication is a valuable parameter to identify if PCR were over amplifying or to find out if there could have been technical artifacts. Lastly, on trimmed reads, one can look at the length distribution to see if the read trimming was not terminated early.

### Genome and Metagenome Assembly
**4. What does it mean to assemble genomic reads and what should the output be?**
A. Assembling genomic reads means reconstructing longer sequences from shorter ones. This is done by finding overlaps between the reads. The output are contigs, which (ideally) will be the size of the full length genetic sequence the reads were first taken from, eg entire chromosomes if sequenced from human or complete plasmids for bacterial genomes. However, in practice this can be difficult to achieve, often resulting in fragmented genomes, or several contigs. For transcriptome-based sequencing (e.g., RNA-seq), the assembled sequences may represent transcripts of varying lengths rather than genomic regions.


5. What information can you get from the plots and reports given by the
assembler (if you get any)?


6. What intermediate steps generate informative output about the assembly?
7. How many contigs do you expect? How many do you obtain?
8. What are “contigs”, “unitigs” and “scaffolds”?
9. Do you expect the same result between different assemblers, for the same
data?
10. What does it mean that coverage of a genome is 98% at depth of 40X?


**11. Would you expect to see other letters than A, T, G, C in the DNA sequence of**
**an assembly? If so, what would they mean?**
A. Besides the A, T, G and C:s, there could be N:s, indicating that the base at that position is unknown due to for example low coverage.

### Assembly evaluation
**12. What are the measures that we can use to summarize the quality of an**
**assembly? Name and explain at least three.**
A. There are several ways to assess an assembly, for instance the total length of the assembly, the number of contigs, and the measures N50 and L50. Preferably the total length of the assembly should be the same as the expected genome size, otherwise it is a sign of missing pieces of the sequence or wrongful duplications.


### Binning
15. Metabat uses information about the contig coverage and tetranucleotide
frequency to classify contigs into bins. What are they?
16. Check how many contigs you have in your metagenome assembly. And look
at how many contigs are in your bins.
a. Do the numbers add up?
b. Is this expected? What does it mean?
### Binning evaluation
17. How does CheckM estimate the completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
### Annotation
18. What is the difference between structural and functional annotation?
19. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?
20. Why is it more difficult to do the functional annotation in eukaryotic genomes?
### Phylogenetic placement
24. How precise are the taxonomic IDs you got?
a. How could you improve them?
b. What are the implications of erroneous IDs to the analyses?
### Mapping
25. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?
26. What percentage of your reads map back to your contigs? Why do you think
that is?
27. What do you interpret from your read coverage differences across the
genome?
### Read counting
29. In the metagenomics project, the data doesn’t offer enough statistical power
for a differential expression analysis. Why not? What can you still tell from the
data only from the read counts?
30. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?
### Expression analyses
31. If your expression results differ from those in the published article, why could
it be?
32. How do the different samples and replicates cluster together?
33. How did you sort your differential expression results? Why?
34. Do you need a normalization step? What would you normalize against? Does
DESeq do it?


## To get a 5:
### Reads quality control
1. How is the quality of your data?
2. How important is read preprocessing for downstream analyses and why?
3. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?
### Reads preprocessing
4. How many reads have been discarded after trimming?
5. How can this affect your future analyses and results?
6. How is the quality of your data after trimming?
7. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
### Genome and Metagenome Assembly
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?
9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?
### Annotation
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?
### Binning evaluation
12. What is the difference between the estimates of “contamination” and
“heterogeneity”?
13. Is it useful to have a rough ID of your assembled genome? Why?
Homology search
14. What is the e-value and the bitscore? How do they relate to your database’s
size? Do we expect low or high values of e-values and bitscores for the best
blast matches?
### Mapping
15. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
16. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?
### Expression analyses
17. What effect and implications does the p-value selection have on the
expression results?
18. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?
19. What would you do to increase the statistical power of your expression
analysis?