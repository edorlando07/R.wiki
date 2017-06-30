    ## Great resource on rpart.plot    http://www.milbo.org/rpart-plot/prp.pdf
    ## If not done already, install package rpart using Tools | Install Packages
    ## If not done already, install package rpart.plot using Tools | Install Packages

    setwd("C:/Users/alfred.orlando/Desktop/AES 2017 Study/MachineLearning")
    getwd()

    library(rpart)
    library(rpart.plot)
    train<-read.csv("GSSTrain.csv", header=TRUE)
    head(train)

    y <- as.factor(train[,12])
    head(y)
    x <- train[,c(2,3,5:11)]
    head(x)
    fit <- rpart(y~.,x)

    ## Plots the decision tree
    rpart.plot(fit, extra = 104, box.palette="Grays", branch.lty=3, nn=TRUE)

    predict(fit,x,type="class")
    sum(y==predict(fit,x,type="class"))/length(y)

    test<-read.csv("GSSTest.csv", header=TRUE)
    head(test)

    y_test <- test[,c(12)]
    head(y_test)
    x_test <- test[,c(2,3,5:11)]
    head(x)

    sum(y_test==predict(fit,x_test,type="class"))/length(y_test)