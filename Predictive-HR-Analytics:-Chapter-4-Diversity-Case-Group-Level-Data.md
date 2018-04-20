#### Predictive HR Analytics: Chapter 4 Diversity Case Group Level Data

###### This case study comes from Predictive HR Analytics: Chapter 4 Diversity Case Group Level Data written by Martin R Edwards and Kirsten Edwards.  The below is exact excerpts from the book. 

###### The variable we want to investigate predictors for is BAME (Black, Asian, or Minority Ethnic), so we note that down as our dependent variable. In this example, variables we have in our data set that we want to test for as to whether they have an impact on BAME prevalence in teams are:

###### - LondonorNot (whether the team is located in London).
###### - Function (which function - Sales or Professional Service).
###### - GroupSize (number of employees in the team).
###### - NumberFeMaleTeamLeads (number of team leads in the team who were female).
###### - PercentMale (percentage of the team made up of males).

```## Get and set working directory

setwd("C:/Users/alfred.orlando/Desktop/Predicitve HR Analytics/Case Studies/Chapter 4/Chapter 4Diversity CASE Group level data")
getwd()

## Assign data set to a data frame
mydata <- read.csv(file="Chapter 4Diversity CASE Group level data.csv", header=TRUE)

head(data)
tail(data)

fit <- lm(BAME ~ LondonorNot + Function + GroupSize + NumberFeMaleTeamLeads + PercentMale, data=mydata)
summary(fit) # show results```


