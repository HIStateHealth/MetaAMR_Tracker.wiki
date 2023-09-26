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

**Purpose**: Initial quality control and metrics for raw sequencing reads.


![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/f174160d-c649-4ba6-8083-4462c9df6e7c)


### Trimmomatic

**Purpose**: Trim or remove low-quality bases and sequences.

![image](https://github.com/HIStateHealth/MetaAMR_Tracker/assets/138935158/61d4f747-9890-44b1-ab3b-10847835f41c)




### Metaphlan4

**Purpose**: Initial, taxonomic profile of microbial communities.

### Kraken2

**Purpose**: Classifies sequences and provides taxonomic identification.

### MEGAHIT

**Purpose**: Assembles high-quality reads into contigs.

### MetaBAT2

**Purpose**: Bins assembled contigs into discrete clusters.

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

