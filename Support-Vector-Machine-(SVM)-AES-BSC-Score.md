    ## The following SVM predicts 2016 AES BSC scores using 2015 Q01-Q06 scores.
    ## Cost = 1 The accuracy of the model is 82.7% on the training set and 69.4% on the test set.  The avg score = 3.60.
    ## Cost = 1000 The accuracy of the model is 100.0% on the training set and 58.7% on the test set
    ## Cost = 10000 The accuracy of the model is 100.0% on the training set and 58.7% on the test set

    ## Great David Mease resource is https://www.youtube.com/watch?v=fmZYH3rmqDQ&t=243s minute 26
    ## Use svm() e1071 in R to fit the Support Vector Machine classifier to the 
    ## last column of the data.
    ## If not done already, install package "e1071" using Tools | Install Packages

    setwd("C:/Users/alfred.orlando/Desktop/AES 2017 Study/ClassificationPredictions")
    getwd()

    cost_param <- 1

    library(e1071)
    train<-read.csv("2015AESTrain.csv", header=TRUE)
    head(train)
    tail(train)

    y <- as.factor(train[,10])
    head(y)
    x <- train[,c(4:9)]
    head(x)

    fit <- svm(x,y, cost=cost_param)

    ## Produces a prediction value based on the training set
    ## NOTE: This will tend to be larger than when you use
    ## against the test set.
    predict(fit,x,type="class")
    sum(y==predict(fit,x,type="class"))/length(y)
    1-sum(y==predict(fit,x))/length(y)

    ## If you wanted to use the test set to compute the Misclassification Error
    ## the following code to use is below:

    test<-read.csv("2016AESTest.csv", header=TRUE)
    head(test)
    tail(test)

    y_test <- as.factor(test[,c(10)])
    head(y_test)
    x_test <- test[,c(4:9)]
    head(x)

    fit_test <- predict(fit, x_test,  cost=cost_param)
    sum(y_test==predict(fit, x_test))/length(y_test)
    1-sum(y_test==predict(fit, x_test))/length(y_test)

    ## The following produces the test set with the prediction in a .csv file
    df = data.frame(x_test, y_test, fit_test)
    write.csv(df, file = "predictAES2016SVMRadialCost01.csv")
