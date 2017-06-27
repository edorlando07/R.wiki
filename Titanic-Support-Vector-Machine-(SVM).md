    ## Use svm() e1071 in R to fit the Support Vector Machine classifier to the 
    ## last column of the data.

    ## If not done already, install package "e1071" using Tools | Install Packages

    setwd("C:/Users/ed.orlando07/Desktop/DataScience/David Mease Videos/DecisionTree")
    getwd()

    library(e1071)
    train<-read.csv("TitanicTrain.csv", header=TRUE)
    head(train)

    y <- as.factor(train[,2])
    head(y)

    ## Adds a column that includes a Cabin abbreviation
    train$cabinAbbrev <-  ifelse(substr(train$Cabin, 1, 1) == "A", "A",
                          ifelse(substr(train$Cabin, 1, 1) == "B", "B",
                          ifelse(substr(train$Cabin, 1, 1) == "C", "C",
                          ifelse(substr(train$Cabin, 1, 1) == "D", "D",
                          ifelse(substr(train$Cabin, 1, 1) == "E", "E",
                          ifelse(substr(train$Cabin, 1, 1) == "F", "F",
                          ifelse(substr(train$Cabin, 1, 1) == "G", "G",
                          ifelse(substr(train$Cabin, 1, 1) == "T", "T",
                          ""))))))))
    head(train)
    train$cabinAbbrev

    y <- as.factor(train[,2])
    head(y)
    x <- train[,c(3)]
    head(x)
    fit <- svm(x,y)

    ## Produces a prediction value based on the training set
    ## NOTE: This will tend to be larger than when you use
    ## against the test set.
    predict(fit,x,type="class")
    sum(y==predict(fit,x,type="class"))/length(y)
    1-sum(y==predict(fit,x))/length(y)