    ## Great resource on rpart.plot    http://www.milbo.org/rpart-plot/prp.pdf
    ## If not done already, install package rpart using Tools | Install Packages
    ## If not done already, install package rpart.plot using Tools | Install Packages

    setwd("C:/Users/ed.orlando07/Desktop/DataScience/David Mease Videos/DecisionTree")
    getwd()

    library(rpart)
    library(rpart.plot)
    train<-read.csv("IrisTrain.csv", header=TRUE)
    head(train)

    y <- as.factor(train[,5])
    x <- train[,1:4]
    fit <- rpart(y~.,x)

    ## Produces a prediction value based on the training set
    ## NOTE: This will tend to be larger than when you use
    ## against the test set.
    sum(y==predict(fit,x,type="class"))/length(y)

    ## Produces a prediction value based on the test set
    ## NOTE: This is the real test since this data
    ## was not a part of the original fitted set. 
    test <- read.csv("IrisTest.csv", header = TRUE)
    y_test <-as.factor(test[,5])
    x_test <-test[,1:4]
    sum(y_test==predict(fit, x_test, type="class"))/length(y_test)

    ## Plots the decision tree
    rpart.plot(fit, box.palette=list("Blues"))

    ## Export prediction values along with original test set
    predictClass <- predict(fit, x_test, type="class")
    df = data.frame(x_test, y_test, predictClass)
    write.csv(df, file = "predictClass.csv")


