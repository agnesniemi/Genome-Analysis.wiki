# Project Report


## 0. Initial notes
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

The measures show fragmented assemblies in both cases, with small N50 and large L50 scores. This means that the assembly resulted in many small contigs, possibly leading to fewer high quality bins later down the pipeline.  


## 4. Pre-Binning read alignment
The binning in the upcoming step groups contigs into bins based on two statistics, the coverage the reads and the tetranucleotide frequency. 
To obtain the coverage, an alignment of the reads to the assembled consensus sequence was necessary. This alignment was performed using the Burrows-Wheeler Aligner (BWA), with the "mem" setting. This setting uses maximum exact matches as a seed and extends the alignment with the affine-gap Smith-Waterman algorithm. Moreover, samtools was used to compress the outputs from the alignment (SAM-file) into binary files (BAM). 


## 5. Binning
For the binning process, MetaBAT v2.12.1 was employed. Prior to binning, a depth file was generated using jgi_summarize_bam_contig_depths, based on the BAM files obtained from read alignments. This step was crucial for optimizing the binning, particularly given the nature of the assemblies.

The assemblies contained a substantial proportion of short contigs, which can compromise the reliability of tetranucleotide frequency-based clustering. Short contigs provide insufficient sequence length to accurately estimate tetranucleotide frequencies, increasing the likelihood that unrelated contigs exhibit similar patterns by chance. This reduces the discriminatory power of sequence composition in binning.

While MetaBAT by default excludes contigs shorter than 1500 bp, the high number of small contigs in our assemblies resulted in a significant portion of the data being filtered out. As a consequence, the depth file became even more critical, as it provided an alternative, coverage-based metric to support accurate binning of the remaining contigs. 

## 6. Post-Binning Quality Control
Evaluation of the bins was executed with CheckW and the result is presented in Table 3 and 4 for the two sites respectively.

Table 3: Quality metrics for the bins obtained from location D1.
| Bin ID | Marker Lineage | # Genomes | # Markers | # Marker Sets | 0 | 1 | 2 | 3 | 4 | 5+ | Completeness | Contamination | Strain Heterogeneity |
|--------|----------------|-----------|-----------|----------------|---|---|---|---|---|----|--------------|----------------|------------------------|
| bin_4 | root (UID1) | 5656 | 56 | 24 | 0 | 0 | 0 | 6 | 3 | 47 | 100.00 | 540.55 | 0.98 |
| bin_31 | k__Bacteria (UID203) | 5449 | 99 | 53 | 3 | 11 | 18 | 29 | 26 | 12 | 94.34 | 164.99 | 11.36 |
| bin_18 | k__Bacteria (UID1453) | 901 | 171 | 117 | 8 | 160 | 3 | 0 | 0 | 0 | 93.59 | 2.14 | 33.33 |
| bin_13 | k__Bacteria (UID1453) | 901 | 171 | 117 | 9 | 159 | 3 | 0 | 0 | 0 | 92.31 | 2.14 | 0.00 |
| bin_16 | k__Bacteria (UID203) | 5449 | 104 | 58 | 34 | 14 | 17 | 20 | 7 | 12 | 89.29 | 182.76 | 2.01 |
| bin_7 | k__Archaea (UID2) | 207 | 145 | 103 | 28 | 115 | 2 | 0 | 0 | 0 | 87.69 | 1.94 | 50.00 |
| bin_11 | f__Rhodobacteraceae (UID3340) | 84 | 568 | 330 | 100 | 465 | 3 | 0 | 0 | 0 | 80.48 | 0.30 | 100.00 |
| bin_22 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 55 | 250 | 5 | 0 | 0 | 0 | 80.37 | 1.23 | 60.00 |
| bin_26 | p__Cyanobacteria (UID2143) | 129 | 472 | 368 | 99 | 370 | 3 | 0 | 0 | 0 | 80.09 | 0.54 | 33.33 |
| bin_32 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 23 | 124 | 0 | 0 | 0 | 0 | 79.67 | 0.00 | 0.00 |
| bin_34 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 49 | 76 | 59 | 4 | 0 | 0 | 73.63 | 42.66 | 40.85 |
| bin_36 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 30 | 111 | 1 | 0 | 0 | 0 | 73.08 | 0.10 | 0.00 |
| bin_37 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 32 | 108 | 2 | 0 | 0 | 0 | 73.07 | 1.25 | 100.00 |
| bin_33 | k__Archaea (UID2) | 207 | 145 | 103 | 51 | 88 | 6 | 0 | 0 | 0 | 72.98 | 5.83 | 0.00 |
| bin_27 | k__Archaea (UID2) | 207 | 149 | 107 | 56 | 37 | 50 | 6 | 0 | 0 | 72.81 | 48.67 | 30.88 |
| bin_6 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 43 | 145 | 0 | 0 | 0 | 0 | 71.60 | 0.00 | 0.00 |
| bin_12 | k__Bacteria (UID2565) | 2921 | 140 | 85 | 32 | 106 | 2 | 0 | 0 | 0 | 69.90 | 1.28 | 0.00 |
| bin_5 | k__Bacteria (UID2565) | 2921 | 146 | 90 | 34 | 111 | 1 | 0 | 0 | 0 | 69.67 | 1.11 | 0.00 |
| bin_23 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 100 | 205 | 5 | 0 | 0 | 0 | 64.07 | 2.70 | 80.00 |
| bin_25 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 78 | 91 | 19 | 0 | 0 | 0 | 57.86 | 8.40 | 84.21 |
| bin_17 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 55 | 86 | 1 | 0 | 0 | 0 | 55.27 | 0.10 | 100.00 |
| bin_9 | k__Archaea (UID2) | 207 | 145 | 103 | 70 | 72 | 3 | 0 | 0 | 0 | 54.85 | 2.91 | 33.33 |
| bin_15 | k__Bacteria (UID2565) | 2921 | 143 | 87 | 64 | 79 | 0 | 0 | 0 | 0 | 54.38 | 0.00 | 0.00 |
| bin_3 | c__Gammaproteobacteria (UID4201) | 1164 | 275 | 174 | 143 | 92 | 38 | 2 | 0 | 0 | 52.60 | 18.71 | 65.91 |
| bin_24 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 81 | 104 | 3 | 0 | 0 | 0 | 51.47 | 2.40 | 66.67 |
| bin_20 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 83 | 63 | 1 | 0 | 0 | 0 | 51.21 | 1.10 | 0.00 |
| bin_35 | k__Bacteria (UID203) | 5449 | 104 | 58 | 48 | 35 | 21 | 0 | 0 | 0 | 48.98 | 6.43 | 0.00 |
| bin_28 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 96 | 91 | 1 | 0 | 0 | 0 | 43.03 | 0.80 | 100.00 |
| bin_8 | c__Gammaproteobacteria (UID4274) | 112 | 581 | 290 | 342 | 225 | 14 | 0 | 0 | 0 | 40.94 | 1.96 | 0.00 |
| bin_19 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 134 | 52 | 2 | 0 | 0 | 0 | 29.15 | 1.60 | 50.00 |
| bin_10 | k__Bacteria (UID3187) | 2258 | 190 | 119 | 133 | 57 | 0 | 0 | 0 | 0 | 28.25 | 0.00 | 0.00 |
| bin_14 | k__Archaea (UID2) | 207 | 145 | 103 | 107 | 33 | 5 | 0 | 0 | 0 | 26.92 | 4.85 | 20.00 |
| bin_29 | k__Bacteria (UID203) | 5449 | 104 | 58 | 89 | 15 | 0 | 0 | 0 | 0 | 24.14 | 0.00 | 0.00 |
| bin_2 | k__Bacteria (UID203) | 5449 | 104 | 58 | 85 | 19 | 0 | 0 | 0 | 0 | 23.04 | 0.00 | 0.00 |
| bin_1 | k__Bacteria (UID203) | 5449 | 104 | 58 | 92 | 10 | 2 | 0 | 0 | 0 | 15.52 | 1.72 | 100.00 |
| bin_21 | root (UID1) | 5656 | 56 | 24 | 54 | 2 | 0 | 0 | 0 | 0 | 2.08 | 0.00 | 0.00 |
| bin_30 | root (UID1) | 5656 | 56 | 24 | 56 | 0 | 0 | 0 | 0 | 0 | 0.00 | 0.00 | 0.00 |

Table 4: Quality metrics for the bins obtained from location D3.
| Bin Id | Marker Lineage | # Genomes | # Markers | # Marker Sets | 0 | 1 | 2 | 3 | 4 | 5+ | Completeness | Contamination | Strain Heterogeneity |
|--------|----------------|-----------|-----------|----------------|---|---|---|---|---|----|--------------|----------------|-----------------------|
| bin_4 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 1 | 146 | 0 | 0 | 0 | 0 | 98.90 | 0.00 | 0.00 |
| bin_15 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 5 | 136 | 1 | 0 | 0 | 0 | 96.48 | 0.10 | 0.00 |
| bin_20 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 11 | 136 | 0 | 0 | 0 | 0 | 94.41 | 0.00 | 0.00 |
| bin_22 | k__Bacteria (UID203) | 5449 | 104 | 58 | 4 | 81 | 19 | 0 | 0 | 0 | 93.10 | 9.48 | 10.53 |
| bin_2 | k__Bacteria (UID203) | 5449 | 104 | 58 | 5 | 45 | 36 | 12 | 4 | 2 | 92.76 | 91.76 | 5.17 |
| bin_19 | k__Bacteria (UID1453) | 901 | 171 | 117 | 25 | 141 | 5 | 0 | 0 | 0 | 89.23 | 2.52 | 40.00 |
| bin_40 | k__Bacteria (UID3187) | 2258 | 188 | 117 | 32 | 147 | 9 | 0 | 0 | 0 | 88.84 | 5.98 | 11.11 |
| bin_23 | c__Gammaproteobacteria (UID4267) | 119 | 544 | 284 | 70 | 464 | 10 | 0 | 0 | 0 | 85.96 | 2.73 | 20.00 |
| bin_45 | k__Bacteria (UID3187) | 2258 | 188 | 117 | 27 | 152 | 8 | 1 | 0 | 0 | 84.31 | 7.26 | 9.09 |
| bin_16 | p__Bacteroidetes (UID2605) | 350 | 316 | 210 | 55 | 252 | 8 | 1 | 0 | 0 | 81.33 | 1.30 | 9.09 |
| bin_10 | k__Bacteria (UID203) | 5449 | 104 | 58 | 50 | 54 | 0 | 0 | 0 | 0 | 81.03 | 0.00 | 0.00 |
| bin_13 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 19 | 127 | 1 | 0 | 0 | 0 | 80.22 | 0.10 | 100.00 |
| bin_17 | k__Bacteria (UID203) | 5449 | 104 | 58 | 13 | 35 | 14 | 41 | 1 | 0 | 79.31 | 42.93 | 34.97 |
| bin_8 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 56 | 131 | 1 | 0 | 0 | 0 | 72.26 | 0.80 | 0.00 |
| bin_34 | f__Rhodobacteraceae (UID3340) | 84 | 568 | 330 | 161 | 401 | 6 | 0 | 0 | 0 | 69.51 | 0.61 | 66.67 |
| bin_30 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 92 | 216 | 2 | 0 | 0 | 0 | 67.66 | 0.45 | 50.00 |
| bin_26 | p__Proteobacteria (UID3880) | 1495 | 261 | 164 | 91 | 165 | 5 | 0 | 0 | 0 | 67.18 | 2.13 | 20.00 |
| bin_42 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 61 | 126 | 1 | 0 | 0 | 0 | 66.40 | 0.80 | 0.00 |
| bin_1 | k__Bacteria (UID1452) | 924 | 151 | 101 | 73 | 78 | 0 | 0 | 0 | 0 | 61.12 | 0.00 | 0.00 |
| bin_46 | k__Bacteria (UID1453) | 901 | 171 | 117 | 72 | 85 | 14 | 0 | 0 | 0 | 57.84 | 7.15 | 7.14 |
| bin_38 | f__Rhodobacteraceae (UID3360) | 56 | 582 | 313 | 269 | 298 | 15 | 0 | 0 | 0 | 57.35 | 2.41 | 53.33 |
| bin_32 | p__Actinobacteria (UID1454) | 732 | 199 | 116 | 78 | 118 | 3 | 0 | 0 | 0 | 52.86 | 1.36 | 100.00 |
| bin_18 | k__Bacteria (UID1453) | 901 | 171 | 117 | 82 | 88 | 1 | 0 | 0 | 0 | 51.28 | 0.85 | 0.00 |
| bin_24 | k__Bacteria (UID203) | 5449 | 104 | 58 | 64 | 40 | 0 | 0 | 0 | 0 | 51.02 | 0.00 | 0.00 |
| bin_6 | k__Bacteria (UID1453) | 901 | 171 | 117 | 100 | 56 | 12 | 3 | 0 | 0 | 47.53 | 12.96 | 0.00 |
| bin_25 | k__Bacteria (UID1453) | 901 | 171 | 117 | 93 | 70 | 8 | 0 | 0 | 0 | 47.49 | 1.92 | 12.50 |
| bin_37 | k__Archaea (UID2) | 207 | 145 | 103 | 79 | 65 | 1 | 0 | 0 | 0 | 45.39 | 0.49 | 100.00 |
| bin_5 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 92 | 94 | 2 | 0 | 0 | 0 | 43.45 | 1.60 | 0.00 |
| bin_31 | p__Proteobacteria (UID3880) | 1495 | 261 | 164 | 157 | 91 | 8 | 4 | 1 | 0 | 40.68 | 8.84 | 3.85 |
| bin_35 | p__Proteobacteria (UID3880) | 1495 | 261 | 164 | 142 | 111 | 8 | 0 | 0 | 0 | 38.42 | 0.82 | 25.00 |
| bin_12 | k__Bacteria (UID203) | 5449 | 104 | 58 | 77 | 26 | 1 | 0 | 0 | 0 | 37.07 | 1.72 | 100.00 |
| bin_36 | k__Bacteria (UID203) | 5449 | 103 | 57 | 74 | 26 | 3 | 0 | 0 | 0 | 35.01 | 0.48 | 100.00 |
| bin_33 | k__Bacteria (UID2569) | 434 | 278 | 186 | 166 | 103 | 8 | 1 | 0 | 0 | 34.87 | 3.32 | 63.64 |
| bin_9 | k__Bacteria (UID203) | 5449 | 104 | 58 | 83 | 21 | 0 | 0 | 0 | 0 | 33.62 | 0.00 | 0.00 |
| bin_28 | o__Actinomycetales (UID1590) | 562 | 286 | 170 | 162 | 123 | 1 | 0 | 0 | 0 | 33.24 | 0.10 | 100.00 |
| bin_14 | o__Cytophagales (UID2936) | 47 | 454 | 336 | 319 | 133 | 2 | 0 | 0 | 0 | 28.34 | 0.60 | 50.00 |
| bin_44 | k__Bacteria (UID203) | 5449 | 104 | 58 | 86 | 18 | 0 | 0 | 0 | 0 | 25.16 | 0.00 | 0.00 |
| bin_43 | k__Archaea (UID2) | 207 | 145 | 103 | 116 | 27 | 2 | 0 | 0 | 0 | 22.49 | 1.94 | 0.00 |
| bin_41 | k__Bacteria (UID3187) | 2258 | 190 | 119 | 148 | 42 | 0 | 0 | 0 | 0 | 17.88 | 0.00 | 0.00 |
| bin_21 | k__Bacteria (UID203) | 5449 | 104 | 58 | 94 | 10 | 0 | 0 | 0 | 0 | 13.79 | 0.00 | 0.00 |
| bin_27 | k__Bacteria (UID203) | 5449 | 104 | 58 | 91 | 13 | 0 | 0 | 0 | 0 | 13.01 | 0.00 | 0.00 |
| bin_39 | k__Archaea (UID2) | 207 | 145 | 103 | 130 | 15 | 0 | 0 | 0 | 0 | 9.71 | 0.00 | 0.00 |
| bin_11 | root (UID1) | 5656 | 56 | 24 | 54 | 2 | 0 | 0 | 0 | 0 | 8.33 | 0.00 | 0.00 |
| bin_3 | k__Bacteria (UID203) | 5449 | 103 | 57 | 101 | 2 | 0 | 0 | 0 | 0 | 3.51 | 0.00 | 0.00 |
| bin_7 | root (UID1) | 5656 | 56 | 24 | 56 | 0 | 0 | 0 | 0 | 0 | 0.00 | 0.00 | 0.00 |
| bin_29 | root (UID1) | 5656 | 56 | 24 | 56 | 0 | 0 | 0 | 0 | 0 | 0.00 | 0.00 | 0.00 |

Despite the large portion of small contigs in the assembly, some bins were of sufficient quality for reliable further analysis, although the majority had a completeness below 70 percent. The bins chosen for continued analysis were those with a completeness above 70 percent and a contamination below 30 percent. Consequently, the bins selected for the different locations were:

Location D1 bins: 6, 7, 11, 13, 18, 22, 26, 32, 33, 36, 37

Location D3 bins: 4, 8, 10, 13, 15, 16, 19, 20, 22, 23, 40, 45

## 7. Annotation
To functionally annotate the high-quality bins identified in the previous step, Prokka was used to predict and annotate genomic features such as coding sequences (CDS), transfer RNAs (tRNAs), ribosomal RNAs (rRNAs), and transfer-messenger RNA (tmRNA). The presence and abundance of these features were quantified for each bin and are summarized in Table 5 and Table 6, corresponding to samples from locations D1 and D3, respectively.

Overall, a substantial number of CDSs were identified across most bins, reflecting the typical gene-rich nature of prokaryotic genomes. The number of tRNAs also appeared within expected ranges, supporting the completeness of the annotations. However, rRNAs and tmRNAs were less frequently detected, which could indicate fragmentation in assemblies.

When comparing bins between the two locations, D3 generally exhibited higher CDS counts and larger total base pair lengths, potentially reflecting more complete or complex genomes. For instance, bins such as bin_15 and bin_23 from D3 contained more than 2,700 predicted CDSs, indicating highly gene-dense bins.

One exception was bin_40, which was excluded from Prokka-based analysis due to insufficient or missing input material. As a result, no annotation files (e.g., .gff, .tsv, or .txt) were generated for this bin, and it was omitted from Tables 5 and 6.

Table 5: A summary of the prokka annotation result for the selected bins for location D1.
Bin | CDS | tRNA | rRNA | tmRNA | Contigs | Bases
-- | -- | -- | -- | -- | -- | --
bin_6 | 1191 | 39 | 1 |   | 46 | 1,425,416
bin_7 | 1239 | 31 | 1 |   | 145 | 958,084
bin_11 | 2193 | 23 |   | 2 | 365 | 2,289,945
bin_13 | 2294 | 39 | 1 | 1 | 138 | 2,340,631
bin_18 | 1700 | 26 | 1 |   | 137 | 1,722,972
bin_22 | 1914 | 36 |   | 1 | 291 | 2,005,761
bin_26 | 1978 | 33 |   | 1 | 238 | 1,633,364
bin_32 | 1390 | 24 | 1 | 1 | 174 | 1,519,317
bin_33 | 1265 | 33 | 1 |   | 155 | 1,024,487
bin_36 | 2288 | 32 |   |   | 501 | 2,847,840
bin_37 | 2800 | 39 |   | 1 | 549 | 3,130,336


Table 6: A summary of the prokka annotation result for the selected bins for location D3.
Bin | CDS | tRNA | rRNA | tmRNA | Contigs | Bases
-- | -- | -- | -- | -- | -- | --
bin_4 | 1598 | 43 | 1 | 2 | 23 | 1,782,064
bin_8 | 1497 | 33 | 1 |   | 158 | 1,754,155
bin_10 | 2423 | 36 | 1 | 1 | 46 | 2,505,410
bin_13 | 1367 | 29 | 1 |   | 181 | 1,483,244
bin_15 | 2768 | 46 |   | 1 | 276 | 3,570,631
bin_16 | 2163 | 25 | 2 |   | 374 | 2,483,483
bin_19 | 2468 | 38 | 1 |   | 184 | 2,522,454
bin_20 | 2225 | 41 | 1 |   | 62 | 2,564,442
bin_22 | 2685 | 41 | 1 |   | 182 | 2,907,704
bin_23 | 2705 | 32 | 1 | 1 | 163 | 2,962,654
bin_45 | 2278 | 21 | 1 | 1 | 280 | 2,311,825


## 8. RNA Mapping
Next, RNA mapping was performed to estimate transcript coverage across the assembled bins. The RNA reads were aligned to the binned genomes using BWA mem, and the resulting SAM files were subsequently converted to BAM format to reduce storage requirements. To enable efficient downstream processing, the BAM files were then sorted and indexed.

## 9. Expression Analysis
For the expression analysis, read counts were obtained using HTSeq, which utilized the GFF annotation files produced by Prokka in combination with the BAM files generated from RNA mapping. This allowed for quantification of the gene expression across each bin, identifying which genes were expressed and to what extent. However, a number of highly expressed genes were annotated as hypothetical proteins, which could not be functionally resolved using Prokka alone.

The expression profiles for each site are summarized in Tables 7 and 8. In site D1, the most highly expressed genes were predominantly annotated as hypothetical proteins. In contrast, for site D3, the most highly expressed genes included Polyribonucleotide nucleotidyltransferase, two hypothetical proteins, and Chaperone protein DnaK. These annotations could potentially be improved or confirmed through additional functional annotation using tools such as eggNOG-mapper.

Furthermore, a general trend of higher gene expression levels was observed in site D1 (oxic conditions) compared to site D3 (hypoxic conditions), indicating possible metabolic or transcriptional differences influenced by the environmental oxygen levels.

Table 7: Summary of gene expression in metagenome-assembled bins from site D1 (oxic conditions). The table shows the total number of expressed genes, the number and percentage of hypothetical proteins among them, and the most highly expressed product in each bin along with its expression count.
| Sample_Bin       | Total_Expressed_Genes | Hypothetical_Proteins | %_Hypothetical | Top_Expressed_Product                                  | Top_Count |
|------------------|------------------------|------------------------|----------------|--------------------------------------------------------|-----------|
| D1_bin_11        | 34                     | 4                      | 11.76%         | cytosol aminopeptidase                                 | 171       |
| D1_bin_13        | 9                      | 0                      | 0.00%          | Chaperone protein DnaK                                 | 29        |
| D1_bin_18        | 18                     | 3                      | 16.67%         | hypothetical protein                                   | 4548      |
| D1_bin_22        | 11                     | 3                      | 27.27%         | hypothetical protein                                   | 288       |
| D1_bin_26        | 31                     | 6                      | 19.35%         | Ferredoxin                                             | 41        |
| D1_bin_32        | 26                     | 9                      | 34.62%         | hypothetical protein                                   | 673       |
| D1_bin_33        | 184                    | 113                    | 61.41%         | hypothetical protein                                   | 1456      |
| D1_bin_36        | 6                      | 0                      | 0.00%          | Negative regulator of genetic competence ClpC/MecB     | 61        |
| D1_bin_37        | 10                     | 6                      | 60.00%         | hypothetical protein                                   | 93        |
| D1_bin_6         | 28                     | 15                     | 53.57%         | hypothetical protein                                   | 424       |
| D1_bin_7         | 359                    | 203                    | 56.55%         | hypothetical protein                                   | 2848      |

Table 8: Summary of gene expression in metagenome-assembled bins from site D3 (hypoxic conditions). The table shows the total number of expressed genes, the number and percentage of hypothetical proteins among them, and the most highly expressed product in each bin along with its expression count.
| Sample_Bin     | Total_Expressed_Genes | Hypothetical_Proteins | %_Hypothetical | Top_Expressed_Product                                  | Top_Count |
|----------------|------------------------|------------------------|----------------|--------------------------------------------------------|-----------|
| D3_bin_10      | 32                     | 8                      | 25.00%         | Alpha-keto acid-binding periplasmic protein TakP       | 52        |
| D3_bin_13      | 51                     | 18                     | 35.29%         | Chaperone protein DnaK                                 | 96        |
| D3_bin_15      | 6                      | 1                      | 16.67%         | 60 kDa chaperonin 1                                    | 14        |
| D3_bin_16      | 21                     | 4                      | 19.05%         | Elongation factor Tu                                   | 88        |
| D3_bin_19      | 6                      | 1                      | 16.67%         | hypothetical protein                                   | 15        |
| D3_bin_20      | 23                     | 8                      | 34.78%         | Polyribonucleotide nucleotidyltransferase             | 98        |
| D3_bin_22      | 117                    | 59                     | 50.43%         | hypothetical protein                                   | 98        |
| D3_bin_23      | 7                      | 0                      | 0.00%          | 60 kDa chaperonin                                      | 45        |
| D3_bin_45      | 30                     | 11                     | 36.67%         | hypothetical protein                                   | 97        |
| D3_bin_4       | 54                     | 31                     | 57.41%         | 30S ribosomal protein S19                              | 88        |
| D3_bin_8       | 6                      | 1                      | 16.67%         | Elongation factor Tu                                   | 26        |


## 10. Taxonomic ID

For the phylogenetic placement of the bins, GTDB-Tk was used. GTDB-Tk compares assembled genomes to a curated set of reference genomes from the Genome Taxonomy Database (GTDB) by identifying and aligning a predefined set of conserved marker genes. The resulting concatenated alignments are placed into a reference phylogenetic tree. Based on the genome's placement in this tree, along with Average Nucleotide Identity (ANI) and Alignment Fraction (AF) metrics, each bin is assigned a taxonomic classification. If a genome is sufficiently similar to a known reference, it is assigned the corresponding taxonomic label; otherwise, it may be classified as taxonomically novel.

Table 9 and 10 below summarize the taxonomic classification and genome comparison metrics for the higher quality selected bins. Each row represents a bin with its hierarchical taxonomic assignment from Domain down to Species level, where available. The Closest Genome Reference column provides the accession or identifier of the nearest known genome based on similarity comparisons. Two key genome similarity metrics are included: ANI, representing the percentage identity shared between the bin and its closest reference genome, AF, indicating the proportion of the genome aligned during comparison. The Assignment Status column categorizes each bin based on taxonomic resolution or novelty, such as "Same species" for high-confidence matches, "Taxonomic novelty" for potentially novel taxa, "Topology only" for bins classified primarily through phylogenetic tree placement without strong reference matches, or "Outside ANI radius" for those bins with related genomes but ANI below species-level thresholds. Cells with "N/A" indicate missing or unavailable data for those metrics or taxonomic ranks.


Table 9: Phylogenetic placement of each bin from the location D1. 
Bin | Domain | Phylum | Class | Order | Family | Genus | Species | Closest Genome Reference | ANI (%) | AF | Assignment Status
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
bin_6 | Archaea | Thermoplasmatota | Poseidoniia | Poseidoniales | Thalassarchaeaceae | MGIIb-O1 | MGIIb-O1 sp016845365 | GCA_016845365.1 | 83.6 | 0.429 | Outside ANI radius
bin_7 | Archaea | Thermoproteota | Nitrososphaeria | Nitrososphaerales | Nitrosopumilaceae | Nitrosopumilus | Nitrosopumilus sp003702465 | GCA_003702465.1 | 99.0 | 0.923 | Same species
bin_11 | Bacteria | Pseudomonadota | Alphaproteobacteria | Rhodobacterales | Rhodobacteraceae | CABZJG01 | CABZJG01 sp902525995 | GCA_902525995.1 | 97.3 | 0.595 | Same species
bin_13 | Bacteria | Actinomycetota | Acidimicrobiia | Acidimicrobiales | Poriferisodaliceae | UBA6944 | UBA6944 sp002296525 | GCA_002296525.1 | 97.81 | 0.941 | Same species
bin_18 | Bacteria | Actinomycetota | Acidimicrobiia | Acidimicrobiales | UBA8592 | UBA8592 | UBA8592 sp002380145 | GCA_011523005.1 | 98.08 | 0.924 | Same species
bin_22 | Bacteria | Actinomycetota | Actinomycetes | S36-B12 | GCA-2699445 | GCA-2699445 | unassigned | GCA_022599915.1 | 91.16 | 0.804 | Outside ANI radius
bin_26 | Bacteria | Cyanobacteriota | Cyanobacteriia | PCC-6307 | Cyanobiaceae | RCC307 | RCC307 sp000063525 | GCA_000063525.1 | 98.53 | 0.972 | Same species
bin_32 | Bacteria | Marinisomatota | Marinisomatia | Marinisomatales | TCS55 | TCS55 | TCS55 sp001577025 | GCA_001577025.1 | 96.5 | 0.788 | Same species
bin_33 | Archaea | Thermoproteota | Nitrososphaeria | Nitrososphaerales | Nitrosopumilaceae | Nitrosopelagicus | Nitrosopelagicus sp001627235 | GCA_001627235.1 | 97.76 | 0.455 | Same species
bin_36 | Bacteria | Planctomycetota | Planctomycetia | Pirellulales | UBA1268 | QWPN01 | QWPN01 sp027592945 | GCA_027592945.1 | 99.61 | 0.907 | Same species
bin_37 | Bacteria | Planctomycetota | Planctomycetia | Pirellulales | UBA1268 | UBA1268 | UBA1268 sp009922585 | GCA_009922585.1 | 98.94 | 0.834 | Same species

Table 10: Phylogenetic placement of each bin from the location D3.
Bin | Domain | Phylum | Class | Order | Family | Genus | Species | Closest Genome Reference | ANI (%) | AF | Assignment Status
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
bin_4 | Bacteria | Marinisomatota | Marinisomatia | Marinisomatales | TCS55 | UBA2126 | unassigned | N/A | N/A | N/A | Topology only
bin_8 | Archaea | Thermoplasmatota | Poseidoniia | Poseidoniales | Thalassarchaeaceae | unassigned | unassigned | N/A | N/A | N/A | Taxonomic novelty
bin_10 | Bacteria | Pseudomonadota | Gammaproteobacteria | Chromatiales | Sedimenticolaceae | VMDJ01 | unassigned | N/A | N/A | N/A | Taxonomic novelty
bin_13 | Bacteria | Marinisomatota | Marinisomatia | Marinisomatales | TCS55 | TCS55 | TCS55 sp001577025 | GCA_001577025.1 | 96.52 | 0.786 | Same species
bin_15 | Bacteria | Planctomycetota | Planctomycetia | Pirellulales | UBA1268 | QWPN01 | QWPN01 sp027592945 | GCA_027592945.1 | 99.49 | 0.892 | Same species
bin_16 | Bacteria | Bacteroidota | Bacteroidia | NS11-12g | UBA9320 | unassigned | unassigned | N/A | N/A | N/A | Taxonomic novelty
bin_19 | Bacteria | Actinomycetota | Acidimicrobiia | Acidimicrobiales | Ilumatobacteraceae | Ilumatobacter_A | unassigned | N/A | N/A | N/A | Topology only
bin_20 | Bacteria | Marinisomatota | UBA8477 | UBA8477 | JABMPR01 | JABMPR01 | unassigned | N/A | N/A | N/A | Topology only
bin_22 | Bacteria | Nitrospinota | Nitrospinia | Nitrospinales | VA-1 | Nitrohelix | unassigned | N/A | N/A | N/A | Topology only
bin_23 | Bacteria | Pseudomonadota | Gammaproteobacteria | Woeseiales | Woeseiaceae | SZUA-117 | unassigned | GCA_029243005.1 | 89.79 | 0.682 | Outside ANI radius
bin_40 | Bacteria | Nitrospinota | Nitrospinia | Nitrospinales | VA-1 | LS-NOB | LS-NOB sp009873635 | GCA_009873635.1 | 98.99 | 0.912 | Same species
bin_45 | Bacteria | Nitrospinota | Nitrospinia | Nitrospinales | VA-1 | UBA8687 | UBA8687 sp009873655 | GCA_009873655.1 | 99.54 | 0.909 | Same species


## 11. Extra analyses
To enhance the functional annotation provided by Prokka and obtain information on the expression of specific gene groups, the output from HTSeq was integrated with additional analyses performed using eggNOG-mapper. The resulting annotations were compared alongside those from Prokka to assess their consistency and to help resolve annotations previously labeled as hypothetical proteins. 

In Table 11 and 12, the previous annotations have been refined using eggNOG-mapper, although only three of the earlier hypothetical proteins could be resolved, all in location D1; namely a Multicopper oxidase in bin 33, a Patatin-like phospholipase for bin 37 and lastly PFAM Ammonia monooxygenase methane monooxygenase for bin 7.

Table 11: A refined functional annotation for the bins related to location D1.
| Sample_Bin | Total_Expressed_Genes | Hypothetical_Proteins | %_Hypothetical | Top_Expressed_Product                  | Top_eggNOG_Description                                                                                   | Top_Count |
|------------|-----------------------|----------------------|----------------|---------------------------------------|----------------------------------------------------------------------------------------------------------|-----------|
| D1_bin_11  | 34                    | 4                    | 13.33%         | cytosol aminopeptidase                | Presumably involved in the processing and regular turnover of intracellular proteins. Catalyzes the removal of unsubstituted N-terminal amino acids from various peptides | 171       |
| D1_bin_13  | 9                     | 0                    | 0.00%          | Chaperone protein DnaK                | Heat shock 70 kDa protein                                                                                 | 29        |
| D1_bin_18  | 18                    | 3                    | 21.43%         | hypothetical protein                  | -                                                                                                        | 4548      |
| D1_bin_22  | 11                    | 3                    | 42.86%         | hypothetical protein                  | -                                                                                                        | 288       |
| D1_bin_26  | 31                    | 6                    | 22.22%         | Ferredoxin                           | Ferredoxin                                                                                               | 41        |
| D1_bin_32  | 26                    | 9                    | 40.91%         | hypothetical protein                  | hypothetical protein                                                                                      | 673       |
| D1_bin_33  | 184                   | 113                  | 62.78%         | hypothetical protein                  | Multicopper oxidase                                                                                       | 1456      |
| D1_bin_36  | 6                     | 0                    | 0.00%          | Negative regulator of genetic competence ClpC/MecB | with chaperone activity ATP-binding                                                                    | 61        |
| D1_bin_37  | 10                    | 6                    | 100.00%        | hypothetical protein                  | Patatin-like phospholipase                                                                                 | 93        |
| D1_bin_6   | 28                    | 15                   | 62.50%         | hypothetical protein                  | hypothetical protein                                                                                      | 424       |
| D1_bin_7   | 359                   | 203                  | 57.18%         | hypothetical protein                  | PFAM Ammonia monooxygenase methane monooxygenase, subunit C                                              | 2848      |

Table 11: A refined functional annotation for the bins related to location D3.
Table
| Sample_Bin | Total_Expressed_Genes | Hypothetical_Proteins | %_Hypothetical | Top_Expressed_Product                          | Top_eggNOG_Description                                                                                             | Top_Count |
|------------|-----------------------|----------------------|----------------|-----------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-----------|
| D3_bin_10  | 32                    | 8                    | 28.57%         | Alpha-keto acid-binding periplasmic protein TakP | Part of the tripartite ATP-independent periplasmic (TRAP) transport system                                          | 52        |
| D3_bin_13  | 51                    | 18                   | 38.30%         | Chaperone protein DnaK                        | Heat shock 70 kDa protein                                                                                           | 96        |
| D3_bin_15  | 6                     | 1                    | 50.00%         | 60 kDa chaperonin 1                           | Prevents misfolding and promotes the refolding and proper assembly of unfolded polypeptides generated under stress conditions | 14        |
| D3_bin_16  | 21                    | 4                    | 23.53%         | Elongation factor Tu                          | This protein promotes the GTP-dependent binding of aminoacyl-tRNA to the A-site of ribosomes during protein biosynthesis | 88        |
| D3_bin_19  | 6                     | 1                    | 50.00%         | hypothetical protein                          | hypothetical protein                                                                                                | 15        |
| D3_bin_20  | 23                    | 8                    | 42.11%         | Polyribonucleotide nucleotidyltransferase    | Ribosomal protein S1                                                                                               | 98        |
| D3_bin_22  | 117                   | 59                   | 52.21%         | hypothetical protein                          | hypothetical protein                                                                                                | 98        |
| D3_bin_23  | 7                     | 0                    | 0.00%          | 60 kDa chaperonin                             | Prevents misfolding and promotes the refolding and proper assembly of unfolded polypeptides generated under stress conditions | 45        |
| D3_bin_4   | 54                    | 31                   | 62.00%         | 30S ribosomal protein S19                     | Protein S19 forms a complex with S13 that binds strongly to the 16S ribosomal RNA                                   | 88        |
| D3_bin_45  | 30                    | 11                   | 42.31%         | hypothetical protein                          | hypothetical protein                                                                                                | 97        |
| D3_bin_8   | 6                     | 1                    | 50.00%         | Elongation factor Tu                          | This protein promotes the GTP-dependent binding of aminoacyl-tRNA to the A-site of ribosomes during protein biosynthesis | 26        |


Moreover, also using eggNOG-mapper, information about COG (Clusters of Orthologous Groups) categories were obtained. When analyzing the distribution of expressed COG categories across the two sampling locations, one notable difference is the relative abundance of category C, which corresponds to Energy production and conversion. A comparison between the oxic site (D1), illustrated in Figure 3, and the hypoxic site (D3), shown in Figure 4, reveals a substantially higher representation of this category at the oxic site. This observation is consistent with biological expectations, as aerobic environments generally support more efficient energy generation processes, such as oxidative phosphorylation, which are less prominent or absent under hypoxic conditions. The higher availability of oxygen at D1 likely facilitates increased metabolic activity and energy production, which is reflected in the greater expression of genes associated with energy metabolism.

![COG_expression_pie_D1](https://github.com/user-attachments/assets/c7de8e70-04fc-43c6-9867-1bf12ec7c67e)

Figure 3: A pie chart revealing the distribution of combined expression of different COG categories of all species (bins) for location D1. 


![COG_expression_pie_D3](https://github.com/user-attachments/assets/3f7df987-e4bb-40ec-9f26-bc745b122800)

Figure 4: A pie chart revealing the distribution of combined expression of different COG categories of all species (bins) for location D3. 

