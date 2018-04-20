## Predictive HR Analytics: Chapter 4 Diversity Case Group Level Data

#### This case study comes from Predictive HR Analytics: Chapter 4 Diversity Case Group Level Data written by Martin R Edwards and Kirsten Edwards.  The below is exact excerpts from the book. 

#### The variable we want to investigate predictors for is BAME (Black, Asian, or Minority Ethnic), so we note that down as our dependent variable. In this example, variables we have in our data set that we want to test for as to whether they have an impact on BAME prevalence in teams are:

###### - LondonorNot (whether the team is located in London).
###### - Function (which function - Sales or Professional Service).
###### - GroupSize (number of employees in the team).
###### - NumberFeMaleTeamLeads (number of team leads in the team who were female).
###### - PercentMale (percentage of the team made up of males).

```
## Get and set working directory

setwd("C:/Users/alfred.orlando/Desktop/Predicitve HR Analytics/Case Studies/Chapter 4/Chapter 4Diversity CASE Group level data")
getwd()

## Assign data set to a data frame
mydata <- read.csv(file="Chapter 4Diversity CASE Group level data.csv", header=TRUE)

head(data)
tail(data)

fit <- lm(BAME ~ LondonorNot + Function + GroupSize + NumberFeMaleTeamLeads + PercentMale, data=mydata)
summary(fit) # show results
```

Coefficients:  | Estimate  | Std. Error  | t-value  |  Pr>t |  Beta  |
------------- | -------------: | -------------: | -------------: | -------------: | -------------: |
(Intercept)           | 0.1992030  | 0.0280904  | 7.091   | 3.16e-12 *** |
LondonorNot           | -0.0851266 |  0.0079754 | -10.674 | < 2e-16 ***  |  -0.361026919
Function              | 0.0376668  |  0.0095606 | 3.940   | 8.94e-05 *** |  0.166045040
GroupSize             | -0.0001020 |  0.0002389 | -0.427  | 0.669        |  -0.014753540
NumberFeMaleTeamLeads | -0.0004358 | 0.0036879  | -0.118  | 0.906        |  -0.004115412
PercentMale           | -0.0002739 | 0.0002237  | -1.225  | 0.221        |  -0.051879505

###### Residual standard error: 0.1033 on 724 degrees of freedom
######  (198 observations deleted due to missingness)
###### Multiple R-squared:  0.174,	Adjusted R-squared:  0.1682 
###### F-statistic: 30.49 on 5 and 724 DF,  p-value: < 2.2e-16

## Summary of Results 
###### (exact quotes from pages 139 - 142)

#### The R-Square is 0.174 which means that 17.4 percent of the variance in BAME prevalence across the teams is accounted for by it shared relationship with the independent variables.  The model's p-value is < 0.001, which means that there is less than 1,000 chance that we would get this result by chance alone, so the model is significant - we should use it!

#### The 2 variables that are statistically significant are LondonOrNot and Function.  To what extent do they contribute?  The Beta vales for our two significant variables are -0.361 for LondonOrNot and 0.166 for Function.  

#### We have a significantly higher proportion of BAME in our team within the Professional Service functions as compared to Sales teams even when we take into account that the diversity levels tend to be much higher in our London teams.  This is potentially very useful information given the fact that there tend to be rather large differences in the general population prevalence of BAME across different geographical locations.  