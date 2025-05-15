## **Overview of the project**

**Objective**

The aim of this project is to enhance the understanding of a bioinformatic pipeline, gaining insights into common methods ranging from data preprocessing and trimming to phylogenetic analysis. This will be achieved by re-analyzing the data and re-evaluating the biological conclusions from a study _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_ conducted by Thrash et. al., (2017).

**Sample and data**

The data to be analyzed were collected as water samples from six different sites between Atchafalaya bay and Terrebonne bay in the northern Gulf of Mexico (Thrash et. al., 2017). However, here, only a subset their data is chosen for re-analysis.  More precisely, the samples originated from the bottom waters at stations D1, D2, D3, E2, E2A and E4 at depths ranging from 8-30 meters, whereas here only samples from D1 and D3 is included. The chosen geographical region experienced seasonal hypoxia in 2013, and during the sampling the concentration of dissolved oxygen (DO) ranged between ~2.2 to 132 µmol · kg^-1. Further, these samples were filtered and purified, and the RNA was rRNA reduced and reverse transcribed into cDNA before sequenced with Illumina HiSeq 2000. DNA and RNA were sequenced separately into 100 bp reads, and the resulting sequences are available at the NCBI SRA repository with accession numbers SAMN05791315 (from station D1) and SAMN05791317 (from station D3) for the DNA, as well as SAMN05791321 (from station D1) and SAMN05791323 (from station D3) for the RNA. 

**Analysis pipeline and associated softwares**

The general procedure of this project is disclosed as a flowchart in Figure 1. Here, the different actions to be performed with the data are illustrated, as well as corresponding methods to achieve them.

<img width="548" alt="Skärmavbild 2025-04-10 kl  15 34 31" src="https://github.com/user-attachments/assets/447d7c7c-21eb-4e2c-88f9-33d4266d5c9f" />

Figure 1: An analysis pipeline describing which procedures to be performed on the data, from preprocessing to the different analyses.

In the time management plan in Table 1, the different steps from the pipeline are listed along with allocated time (dates and estimated time consumption). Ideally, the different analyses are performed before or at that date. The table is color coordinated, with green as completed, yellow as ongoing and gray as remaining. Orange rows indicate mandatory lab sessions, to more strictly follow up with the plan. 

Table 1: Time management plan

<img width="430" alt="Skärmavbild 2025-05-15 kl  08 49 20" src="https://github.com/user-attachments/assets/a6c21312-9cc2-46a0-ac97-656369c3a2a1" />


**Data Management Plan**

genome_analyses/  
├── analyses  
│   ├── 01_preprocessing  
│   │   ├── trimming_software  
│   │   │   ├── conditionA.trim.fastq.gz -> ../../../data/trimmed_data/SRR00001.trimmed.fastq.gz  
│   │   │   └── conditionB.trim.fastq.gz -> ../../../data/trimmed_data/SRR00002.trimmed.fastq.gz  
│   │   ├── fastqc_raw  
│   │   │   └── fastqc_report.txt  
│   │   └── fastqc_trim  
│   │       └── fastqc_report.txt  
│   ├── 02_metagenome_assembly  
│   │   ├── assembly_softwareA_settingsX  
│   │   └── assembly_softwareB_settingsX  
│   └── 03_structural_annotation  
│       └── annotation_software_settingsX  
├── code  
│   ├── 0_gather_data.sh  
│   ├── 1_preprocessing.sh  
│   ├── 2_genome_assembly.sh  
│   └── 3_structural_annotation.sh  
└── data  
    ├── metadata  
    │   └── sample_information.csv  
    ├── raw_data  
    │   ├── SRR000002.fastq.gz  
    │   └── SRR00001.fastq.gz  
    └── trimmed_data  
        ├── SRR00001.trimmed.fastq.gz  
        └── SRR00002.trimmed.fastq.gz  



