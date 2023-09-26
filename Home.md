# ARM Pipeline Workflow Documentation

## Table of Contents

- [Introduction](#introduction)
- [Workflow Overview](#workflow-overview)
- [Tools and Programs](#tools-and-programs)
  - [FastQC](#fastqc)
  - [Trimmomatic](#trimmomatic)
  - [Metaphlan4](#metaphlan4)
  - [Kraken2](#kraken2)
  - [MEGAHIT](#megahit)
  - [MetaBAT2](#metabat2)
  - [QUAST](#quast)
  - [AMR Finder](#amr-finder)
  - [PlasmidFinder](#plasmidfinder)
  - [VirSorter2](#virsorter2)
- [Nextflow Implementation](#nextflow-implementation)
- [Execution](#execution)

---

## Introduction

This documentation outlines the ARM (Antimicrobial Resistance Monitoring) pipeline workflow we've developed. The pipeline uses a series of bioinformatics tools to process and analyze Next-Generation Sequencing (NGS) data for antimicrobial resistance monitoring.

---

## Workflow Overview

1. Initial Quality Control (FastQC)
2. Read Trimming (Trimmomatic)
3. Preliminary Classification (Metaphlan4 and Kraken2)
4. Sequence Assembly (MEGAHIT)
5. Binning (MetaBAT2)
6. Assembly Quality Control (QUAST)
7. AMR Abundance Calculation (AMR Finder)
8. Plasmid Identification (PlasmidFinder)
9. Virus Classification (VirSorter2)

---

## Tools and Programs

### FastQC

**Purpose**: FastQC serves as an initial quality control step for assessing the quality of raw high-throughput sequencing data in the "MetaAMRTracker" pipeline. By generating detailed reports on various metrics such as base quality, sequence duplication levels, overrepresented sequences, and adapter content, FastQC provides a comprehensive overview of the data quality. These insights are crucial for ensuring that only high-quality reads are included in subsequent analyses, thereby enhancing the reliability and accuracy of the pipeline's outcomes.

In the "MetaAMRTracker" pipeline, FastQC is specifically run before any preprocessing steps like trimming. Its results guide the subsequent use of tools like Trimmomatic, by highlighting the areas of the raw data that require cleaning or trimming.


![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/f174160d-c649-4ba6-8083-4462c9df6e7c)


### Trimmomatic

**Purpose**: Trimmomatic is a widely-used software tool designed for trimming and quality control of next-generation sequencing (NGS) data. It effectively removes adapter sequences, trims low-quality bases, and performs various other preprocessing steps to clean the raw sequencing reads. This is crucial for metagenomic studies where the quality of the initial data can significantly impact downstream analyses.

In the context of the "MetaAMRTracker" pipeline, which aims to track and annotate antimicrobial resistance (AMR) genes in bacterial communities from wastewater samples, Trimmomatic serves as the initial quality control mechanism. By cleaning the raw sequence data, it ensures that only high-quality reads are used in subsequent steps like gene annotation, resistance profiling, and machine learning analyses. This increases the accuracy and reliability of the AMR tracking, thereby making the pipeline more robust and effective.

![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/61d4f747-9890-44b1-ab3b-10847835f41c)




### Metaphlan4

**Purpose**:

MetaPhlAn4 (Metagenomic Phylogenetic Analysis version 4) is employed in the "MetaAMRTracker" pipeline as a tool for taxonomic profiling of metagenomic samples. Leveraging a database of unique clade-specific marker genes, MetaPhlAn4 provides detailed insights into the composition of microbial communities present in the wastewater samples.

In the context of tracking antimicrobial resistance (AMR), understanding the microbial diversity is essential for correlating the presence of resistance genes with specific bacterial taxa. This is particularly relevant in complex environments like wastewater, where multiple bacterial species can co-exist. By providing a high-resolution taxonomic breakdown, MetaPhlAn4 aids in identifying potential bacterial hosts of AMR genes, thereby enriching the interpretability and actionability of the pipeline’s findings.

![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/d83b8f4b-cca7-4022-a907-3022f2248d40)


### Kraken2

**Purpose**: Kraken2 is used for taxonomic classification of metagenomic sequences. It identifies the microbial organisms present in a wastewater sample. In the MetaAMRTracker pipeline, Kraken2 helps to associate identified antimicrobial resistance genes with specific microbial species.

Kraken2 operates by taking short DNA sequence reads and classifying them based on a pre-built database of known genomes. It breaks down each read into k-mers, which are smaller pieces of DNA, and then uses these k-mers to match against its database. By doing this, Kraken2 can quickly identify the microbial species present in your sample. 


![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/e9367efb-6f83-44a5-aa00-7ff2532d8f15)



### MEGAHIT

**Purpose**: MegaHit is used in the MetaAMRTracker pipeline to assemble DNA reads into longer sequences known as contigs. It constructs a de Bruijn graph from the input reads and traverses this graph to generate **_contigs_**. These contigs serve as the basis for downstream analyses like taxonomic identification and AMR gene detection in wastewater samples.

![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/c7cb67b3-87e6-4898-a8f8-c776c604e85b)


### MetaBAT2

**Purpose**: Bins assembled contigs into discrete clusters. MetaBAT 2 is employed in the MetaAMRTracker pipeline to bin assembled contigs into putative individual genomes, or "bins". It uses both sequence composition and abundance information to group contigs that likely originate from the same genome. This allows for more targeted downstream analysis, such as identifying antimicrobial resistance genes specific to certain bacterial taxa in wastewater samples.

![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/e01cfbd8-ec93-4d2b-b7ce-feeb510a9e61)


### QUAST

**Purpose**: Metrics for assessing quality of assembled contigs.

### AMR Finder

**Purpose**: Identifies and calculates the abundance of antimicrobial resistance genes.

### PlasmidFinder

**Purpose**: Distinguishes between chromosomal and plasmid DNA.

### VirSorter2

**Purpose**: Classifies sequences as viral or bacterial.

---

## Nextflow Implementation

Nextflow is used as the workflow manager. The Nextflow script includes all the steps needed to execute these tools in sequence.

---

## Execution

Execute the workflow via command line once the Nextflow script is ready. Logs and outputs at each stage are saved for analysis and troubleshooting.

