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
      fit, extra = 104, box.palette=c("indianred1", "gray"), 
      branch.lty=3, nn=TRUE
      )

    ## The decision tree image can be found at http://rpubs.com/edorlando07/287255

    ## Produces a prediction value based on the training set
    ## NOTE: This will tend to be larger than when you use
    ## against the test set.
    predict(fit,x,type="class")
    sum(y==predict(fit,x,type="class"))/length(y)


    ## Read in the test set and get predictions
    ## No prediction value will be available since
    ## the predictions were not given as part of the
    ## kaggle set https://www.kaggle.com/c/titanic/data
    test<-read.csv("TitanicTest.csv", header=TRUE)
    head(test)

    ## Adds a column that includes a Cabin abbreviation
    test$cabinAbbrev <-  ifelse(substr(test$Cabin, 1, 1) == "A", "A",
                         ifelse(substr(test$Cabin, 1, 1) == "B", "B",
                         ifelse(substr(test$Cabin, 1, 1) == "C", "C",
                         ifelse(substr(test$Cabin, 1, 1) == "D", "D",
                         ifelse(substr(test$Cabin, 1, 1) == "E", "E",
                         ifelse(substr(test$Cabin, 1, 1) == "F", "F",
                         ifelse(substr(test$Cabin, 1, 1) == "G", "G",
                         ifelse(substr(test$Cabin, 1, 1) == "T", "T",
                         ""))))))))
    head(test)
    test$cabinAbbrev

    x_test <- test[,c(2, 4:7, 9,11,12)]
    head(x)
    fit_test <- rpart(y~.,x)

    ## Export prediction values along with original test set
    predictTestClass <- predict(fit_test, x_test, type="class")
    predictTestClass
    df = data.frame(x_test, predictTestClass)
    write.csv(df, file = "predictTitanicClass.csv")