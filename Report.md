# Project Report


## 0. Introduction
- For precise implementation details, please consult the code section.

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
To enhance the quality of the RNA reads, trimming was employed. 

### 1.3 Post-Trimming Quality Control

## 2. Metagenome Assembly

## 3. Quality Control of Assembly

## 4. Pre-Binning read alignment

## 5. Binning

## 6. Post-Binning Quality Control

## 7. Annotation

## 8. RNA Mapping

## 9. Expression Analysis

## 10. Taxonomic ID

## Summary and Conclusions
