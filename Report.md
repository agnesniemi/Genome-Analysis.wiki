# Project Report


## 0. Introduction
- For precise implementation details, please consult the code section.
- The samples from the different sites were handled separately through the entire process to enable a comparison at the end. 

## 1. Preprocessing
To elevate the chances of high quality results, the raw data was first quality controlled and preprocessed accordingly.

### 1.1 Initial Quality Control
In the initial quality control, both the raw RNA and DNA reads were examined using FastQC. The FastQC reports provided information about quality metrics such as per-base quality score, number of reads with average quality score, duplicate reads, adapter content, and N-content. Since the DNA reads were already trimmed, these measures showed an overall high quality of these, with high per-base quality scores displayed in Figure 1. The FastQC report also revealed low number of duplicates, minimal N-content and that adapters had already been successfully removed. Consequently, these reads were considered to be of sufficient quality and no additional trimming was performed. 

![multiqc_trim_dna](https://github.com/user-attachments/assets/7908e272-0366-4c07-b682-bacb8b9b9506)
Figure 1: A compilation of the FastQC "per-base quality scores" for all pre-trimmed DNA reads (both forward and reverse for both sites).

Regarding the untrimmed RNA reads, the FastQC report disclosed poor per-base quality scores, especially towards the ends of the reads. This is illustrated in Figure 2. In addition, the report revealed presence of adapters and significant read duplication. However, the N-content was low. Altogether, the quality was inadequate and the reads was trimmed before subsequent processing and analyses.  

![multiqc_untrim_rna](https://github.com/user-attachments/assets/b6835831-1b70-4d9b-a1e1-4f8388c45c66)
Figure 2: A compilation of the FastQC "per-base quality scores" for all untrimmed RNA reads (both forward and reverse for both sites).

### 1.2 RNA trimming
To enhance the quality of the RNA reads, trimming was employed. Considering the FastQC report, the primary concerns to handle were the presence of the adapters, duplicate reads and the low quality at the ends. To achieve this, Trimmomatic/0.39 was run in paired end (PE) mode with ILLUMINACLIP:$ADAPTERS:2:30:10 to remove adapters and LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:40 to obtain an overall high quality. The settings for the adapter removal means that 2 mismatches are allowed, the palindromic clip threshold is 30 and the simple clip threshold is 10. The LEADING:3 and TRAILING:3 means that the bases at the ends are clipped as long as they hold a score of 3 or less, while SLIDINGWINDOW:4:20 uses a sliding window of 4 bases, and if the quality falls below 20 the read is clipped. Ultimately, MINLEN:40 ensures that only reads longer than 40 bp are kept. Besides this, only the reads where both pairs survived the trimming were used in upcoming analyses. 

### 1.3 Post-Trimming Quality Control
The post-trimming quality control showed enhanced quality of all measures. Namely, the adapter content went from ranging between 25-35 percent to 1.5-3 percent, there was minimal N-content and the overall per-base quality was enhanced, in particular at the previously problematic ends (Figure 3). The level of duplicate sequences was reduced; however, FastQC still reports warnings related to duplication.

![multiqc_trim_rna](https://github.com/user-attachments/assets/3d2e5703-158e-4394-93d1-86b2b413b99d)
Figure 2: A compilation of the FastQC "per-base quality scores" for all trimmed RNA reads (both forward and reverse for both sites).


## 2. Metagenome Assembly
Processing the data from each site separately, the reads were assembled into contigs using MEGAHIT. The assembler was run with the options --k-min 21 --k-max 81 --k-step 20. Given that the DNA read lengths were primarily 101 base pairs, a minimum k-mer size of 21 was selected to ensure sensitivity, particularly for detecting low-abundance species. A maximum k-mer size of 81 was chosen to improve assembly accuracy and to better resolve repetitive regions. The step size of 20 allowed MEGAHIT to evaluate k-mer sizes of 21, 41, 61, and 81, balancing the ability to identify an optimal k-mer size with computational efficiency. While using a smaller step size could offer finer granularity in k-mer selection, it would also increase computational demands and memory usage.


## 3. Quality Control of Assembly
To check the quality of the assembly, QUAST was used. Since the samples from the different locations were assembled separately, two assemblies were obtained. A summary of quality measures for each assembly, both from location D1 (oxic) and D3 (hypoxic) are found in Table 1 and 2 respectively.

Table 1: Quality measures for the assembly from the oxic location D1.
| Metric | Value |
|--------|--------|
| Total number of contigs | 204 876 |
| Largest contig | 107 401 bp |
| Total length (>= 1000 bp) | 157 Mbp |
| N50 | 1388 bp |
| L50 | 40 279 bp |



Table 2: Quality measures for the assembly from the hypoxic location D3.
| Metric | Value |
|--------|--------|
| Total number of contigs | 178 103 |
| Largest contig | 343 433 bp |
| Total length (>= 1000 bp) | 136 Mbp |
| N50 | 1368 bp |
| L50 | 31 985 bp |

The measures show fragmented assemblies in both cases, with small N50 and large L50 scores. This means that the assembly resulted in many small contigs, possibly leading to fewer high quality bins later in the pipeline.  


## 4. Pre-Binning read alignment

## 5. Binning

## 6. Post-Binning Quality Control

## 7. Annotation

## 8. RNA Mapping

## 9. Expression Analysis

## 10. Taxonomic ID

## Summary and Conclusions
