    ## Use knn() in R to fit the 1-nearest neighbor classifier to the 
    ## last column of the data.

    ## If not done already, install package class using Tools | Install Packages

    setwd("C:/Users/alfred.orlando/Desktop/Ed Files/Files/Data Mining/DecisionTree")
    getwd()

    library(class)
    train<-read.csv("TitanicTrain.csv", header=TRUE)
    head(train)

    ## Changes Survived column from 0/1 to Died/Survived
    train$Survived <- ifelse(train$Survived == 0, "Died", "Survived")

    head(train)
    train$Age

    y <- as.factor(train[,2])
    head(y)

    ## This algorighm uses SibSp, Parch, and Fare columns only
    ## The knn() algo cannot have any facotrs or missing data
    x <- train[,c(7,8,10)]
    head(x)

    ## In knn(), you are supposed to have the (train X, test Y, train Y)  
    ## Here we are simply testing the accuracy on the training set
    fit <- knn(x,x,y)
    sum(y==fit)/length(y)
    1-sum(y==fit)/length(y)

    ## If you wanted to use the test set to compute the Misclassification Error
    ## the following code to use is below:

    test <- read.csv("TitanicTest.csv", header=TRUE)
    head(test)
    test$Fare <- ifelse(is.na(test$Fare) == TRUE, 0, test$Fare)
    x_test <- test[,c(6,7,9)]
    x_test

    fit_test <-knn(x,x_test,y)
    fit_test

    ## The following produces the test set with the prediction in a .csv file
    x_test$fit_test <- fit_test
    x_test
    write.csv(x_test, file = "predictTitanicClassKNN.csv")
