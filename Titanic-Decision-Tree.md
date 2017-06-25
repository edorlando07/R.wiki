    ##![](http://rpubs.com/edorlando07/287255)   
    ## Great resource on rpart.plot    http://www.milbo.org/rpart-plot/prp.pdf
    ## If not done already, install package rpart using Tools | Install Packages
    ## If not done already, install package rpart.plot using Tools | Install Packages

    setwd("C:/Users/alfred.orlando/Desktop/Ed Files/Files/Data Mining/DecisionTree")
    getwd()

    library(rpart)
    library(rpart.plot)
    train<-read.csv("TitanicTrain.csv", header=TRUE)
    head(train)

    ## Changes Survived column from 0/1 to Died/Survived
    train$Survived <- ifelse(train$Survived == 0, "Died", "Survived")
    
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
    x <- train[,c(3, 5:8, 10,12,13)]
    head(x)
    fit <- rpart(y~.,x)

    ## Plots the decision tree
    rpart.plot(
            fit, extra = 104, box.palette=list("GnBu"), 
            branch.lty=3, shadow.col="gray", nn=TRUE
            )

    ## The decision tree image can be found at http://rpubs.com/edorlando07/287255

    ## Produces a prediction value based on the training set
    ## NOTE: This will tend to be larger than when you use
    ## against the test set.
    predict(fit,x,type="class")
    sum(y==predict(fit,x,type="class"))/length(y)