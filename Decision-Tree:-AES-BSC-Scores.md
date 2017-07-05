    ##The following Decision Tree predicts 2016 AES BSC scores using 2015 Q01-Q06 scores.
    ## The actual average color in 2016 for AES was 3.75.

    ## The accuracy of the model is 80.1% on the training set and 57.5% on the test set.  The avg color = 4.00.
    ## The color with the highest count in 2016 was Yellow at 30%

    ## Great resource on rpart.plot    http://www.milbo.org/rpart-plot/prp.pdf
    ## If not done already, install package rpart using Tools | Install Packages
    ## If not done already, install package rpart.plot using Tools | Install Packages

    setwd("C:/Users/alfred.orlando/Desktop/AES 2017 Study/ClassificationPredictions")
    getwd()

    library(rpart)
    library(rpart.plot)
    train<-read.csv("2015AESTrain.csv", header=TRUE)
    head(train)
    tail(train)

    y <- as.factor(train[,10])
    head(y)
    x <- train[,c(4:9)]
    head(x)
    fit <- rpart(y~.,x)

    ## Plots the decision tree
    rpart.plot(fit, extra = 104, box.palette="Grays", branch.lty=3, nn=TRUE)

    predict(fit,x,type="class")
    sum(y==predict(fit,x,type="class"))/length(y)

    test<-read.csv("2016AESTest.csv", header=TRUE)
    head(test)
    tail(test)

    y_test <- as.factor(test[,c(10)])
    head(y_test)
    x_test <- test[,c(4:9)]
    head(x)

    ## Prediction Accuracy with test data
    sum(y_test==predict(fit,x_test,type="class"))/length(y_test)

    ## Export prediction values along with original test set
    predictClass <- predict(fit, x_test, type="class")
    df = data.frame(x_test, y_test, predictClass)
    write.csv(df, file = "predictAES2016DecisionTree.csv")
