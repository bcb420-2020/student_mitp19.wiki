# Journal Entry #9 - A3

### Table of contents
1. [Objective](#objective)
2. [Date and Time](#date-and-time)
3. [Progress](#progress)
4. [Notes and References](#notes-and-references)

### Date and Time ###
* Started: March, Feb 13, 2020
* Status: Incomplete
* Total Time Spent: 0 hours

### Objectives and Time Spent ###
1. Conduct non-thresholded gene set enrichment analysis using ranked set of genes from A2 - 30 minutes
2. Create an enrichment map in Cytoscape to visualize GSEA results. 
3. Perform post-analysis on dark matter

### Progress ###
**Non-thresholded gene set enrichment analysis**
* Ranked list was created in A2, just needed to extract the needed columns here.  

**Using GSEA**\
Parameters:
* genesets from the baderlab geneset collection from March 1, 2020 containing GO biological process, no IEA and pathways.
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation

**Using Cytoscape and EnrichmentMap**\
Enrichment Map Parameters:
* FDR cutoff: 0.01
* Dataset: GSEA results - March 13

**Network Details:**
* Blue = downregulated 
* Red = upregulated
### Notes and References ###
- [1] [Paper related to the data](https://www.ncbi.nlm.nih.gov/pubmed/29658882)

**Notes from Lecture:**
- Using GSEA: 
  - Download gene set list from Badar Lab website. 
  - Required for GSEA: Gene list file ranked scores of our genes from A1. 2 columns
  - Get command from GSEA gui and run command in R (recommended for the assignment) 
  - Collapse should be "No_Collapse" 
  - There is a GSEA library for R - DO NOT USE (has not been updated) 

- Cytoscape: 
  - Use 3.7.2 version
