# Journal Entry #4 - A1

### Table of contents
1. [Objective](#objective)
2. [Date and Time](#date-and-time)
3. [Progress](#progress)
4. [Notes and References](#notes-and-references)

### Date and Time ###
* Started: Thursday, Jan 23, 2020
* Completed: **Incomplete**
* Total Time Spent: 45 minutes

### Objectives and Time Spent ###
1. Choose a dataset - 60 minutes
2. Environment Setup - 30 minutes
3. Clean data - 15 minutes 
4. Normalize data - 60 minutes
5. Map to HUGO symbols - 45 minutes
6. Interpret the data - 30 minutes
7. Answering the assignment questions - 30 minutes 

### Progress ###
**Finding a Dataset:**
- Found a [sleep-related dataset](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE49800)
- Claimed the dataset by adding it to the Student Wiki
- Need to understand and document what all these parts of the downloaded dataset means:
![Screen Shot 2020-01-29 at 1 43 51 PM](https://user-images.githubusercontent.com/8773446/73386755-6b8e2d80-429d-11ea-9901-2d2b914cd946.png)
- Okay so, the dataset I chose originally (first bullet point) does not have raw count data, so found another dataset to use now, [sleep-related again](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE108539)

**Environment Setup**
- Found a [script](https://www.ncbi.nlm.nih.gov/geo/geo2r/?acc=GSE49800) to load data from the GEO servers
- #TODO: Need to still properly setup docker... moving on for now.
- No need to setup up docker, only submitting Rmd file
- a1-notebook.Rmd was an initial shot at setting up, abandoning this file now, using **a1.Rmd**

**Summary of paper related to the (new) dataset**

**Cleaning the data**
- The dataset was already filtered: 

**Identifying the unmapped genes:**
- Found this new package that searches for identifiers in a live, [up-to-date database](https://rdrr.io/github/tamerh/biobtreeR/)
  - Not many of the genes are being mapped here either, takes a really long time to load the database, so do not think it is worth it to use this. 

### Notes and References ###
- [1] [Paper related to the **old** dataset](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3954174/)
- [2] [Step-by-Step guide on expression data analysis](https://mkempenaar.github.io/gene_expression_analysis/chapter-3.html#loading-data)
- [3] [R Markdown reference](https://rmarkdown.rstudio.com/lesson-2.html)
- [4] [**New** paper related to the **new** data](https://www.ncbi.nlm.nih.gov/pubmed/29658882)
- [5] [Biobtree identifier search paper](https://doi.org/10.12688/f1000research.17927.4)