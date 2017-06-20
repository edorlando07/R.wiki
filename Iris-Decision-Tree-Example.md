    ## If not done already, install package rpart using Tools | Install Packages

    setwd("C:/Users/alfred.orlando/Desktop/Ed Files/Files/Data Mining/DecisionTree")
    getwd()

    library(rpart)
    train<-read.csv("IrisTrain.csv", header=TRUE)
    head(train)

    y <- as.factor(train[,5])
    x <- train[,1:4]
    fit <- rpart(y~.,x)

    ## Produces a prediction value based on the training set
    ## NOTE: This will tend to be larger than when you use
    ## against the test set.
    sum(y==predict(fit,x,type="class"))/length(y)