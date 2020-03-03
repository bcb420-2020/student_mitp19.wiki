# Journal Entry #6 - A2 

### Table of contents
1. [Objective](#objective)
2. [Date and Time](#date-and-time)
3. [Progress](#progress)
4. [Notes and References](#notes-and-references)

### Date and Time ###
* Started: Thursday, Feb 25, 2020
* Completed: **Incomplete**
* Total Time Spent: 4.75 hours

### Objectives and Time Spent ###
1. Calculate p-values for each of the genes in your expression set. - 60 minutes
2. Multiple hypothesis testing - 45 minutes
3. Show the amount of differentially expressed genes using an MA Plot or a Volcano plot. Highlight genes of interest. - 30 minutes 
4. Visualize your top hits using a heatmap - 60 minutes
5. Gene Set Analysis - 90 minutes

### Progress ###
**Nesting A1 Notebook**
* Code for this in R Markdown: > {r nest a1, message=FALSE, warning=FALSE, child='a1.Rmd', include=FALSE, results='hide'}
* Can't seem to find a way to hide the text portion of A1.

**Heatmap - Unfiltered:**
* This takes a super super long time to process
* Update: Discussion board says we do not need to show a heatmap of the non-thresholded data. 

**P-Value Calculation:**
* This was straight forward.
* Used an ANOVA instead of the T-test as we have 6 different conditions (i.e. timepoints). 

**Visualizing top hits with heat map**
* Did this for Quasi and Limma models. Both models look very similar. 

**Visualizing top hits with heat map**
* Looks like GProfiler is a good candidate 
* Using Web UI, seems like we are getting some good results here. 
* Implemented R GProfiler library into the notebook for streamlined analysis. 

### Notes and References ###
- [1] [Paper related to the data](https://www.ncbi.nlm.nih.gov/pubmed/29658882)

**Notes from lecture:**
Lecture 6 Notes for A2: 
Make sure to recap A1 at the start of A2. 
- Can import A1 notebook in A2. 
- Use corrected P-value (not P-value as shown in slides)
- Start with strongest signals and go from there (i.e. most common genes in our dataset). 
- Common thresholds p < 0.05

**TODO:**
1. Need to run differential analysis on dataset 
2. Use gene set analysis tools
  - On both Upregulated genes downregulated genes (differences, etc) 
  - Benjamini-Hochberg = Testing 
  - Geneprofiler thresholders 200 <= 300 
