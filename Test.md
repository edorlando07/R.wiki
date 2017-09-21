---
  title: "Exploring the BRFSS data"
output: 
  html_document: 
  fig_height: 4
highlight: pygments
theme: spacelab
---
  
  ## Setup
  
  ### Load packages
  
  ```{r load-packages, message = FALSE}
library(ggplot2)
library(dplyr)
```

### Load data

Make sure your data and R Markdown files are in the same directory. When loaded
your data file will be called `brfss2013`. Delete this note when before you submit 
your work. 

```{r load_data}
load("brfss2013.RData")
```

List the names of the variables.

```{r column_headers}
names(brfss2013)
```