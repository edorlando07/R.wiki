     setwd("C:/Users/ed.orlando07/Desktop/DataScience/Coursera/DataScience/02 R Programming")
     getwd()  
     df<-read.csv(file="Arbuthnot.csv", header = TRUE)  
     head (df)  
     tail(df)  

     ###Load required libraries  
     library(dplyr)  
     library(ggplot2)  
     library(statsr)  

     ##View number of records and columns  
     dim(df)  

     ##View names of variables in the set  
     names(df)  

     ##Investigate the boys column in data set  
     df$boys  

     df$total<-df$boys + df$girls  

     ##Plot total over time  
     ggplot(data = df, aes(x = year, y = total)) +  
     geom_line()

![Scatterplot - Total Count v Time](http://rpubs.com/edorlando07/303651)