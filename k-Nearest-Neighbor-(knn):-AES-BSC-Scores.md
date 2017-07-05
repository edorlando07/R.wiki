    ## The following knn predicts 2016 AES BSC scores using 2015 Q01-Q06 scores.
    ## The actual average color in 2016 for AES was 3.75.

    ## Using k = 1, the accuracy of the model is 100.0% on the training set and 53.1% on the test set.  Avg Color = 3.61
    ## Using k = 2, the accuracy of the model is 82.7% on the training set and 51.8% on the test set.  Avg Color = 3.49
    ## Using k = 3, the accuracy of the model is 82.1% on the training set and 56.8% on the test set.  Avg Color = 3.50
    ## Using k = 4, the accuracy of the model is 80.1% on the training set and 56.9% on the test set.  Avg Color = 3.56
    ## Using k = 5, the accuracy of the model is 79.4% on the training set and 63.8% on the test set.  Avg Color = 3.79
    ## The color with the highest count in 2016 was Yellow at 30%    

    ## Use knn() in R to fit the 1-nearest neighbor classifier to the 
    ## last column of the data.
    ## If not done already, install package class using Tools | Install Packages
    ## Good David Mease reference - starts at minute 11 https://www.youtube.com/watch?v=fmZYH3rmqDQ&t=243s

    setwd("C:/Users/alfred.orlando/Desktop/AES 2017 Study/ClassificationPredictions")
    getwd()

    ## Sets the number of neighbors used in the knn algorithm
    ## The default is equal to 1
    k_param <- 1

    library(class)
    train<-read.csv("2015AESTrain.csv", header=TRUE)
    head(train)
    tail(train)

    ## This algorighm uses SibSp, Parch, and Fare columns only
    ## The knn() algo cannot have any factors or missing data
    y <- as.factor(train[,10])
    head(y)
    x <- train[,c(4:9)]
    head(x)

    ## In knn(), you are supposed to have the (train X, test Y, train Y)  
    ## Here we are simply testing the accuracy on the training set
    fit <- knn(x,x,y, k = k_param)
    sum(y==fit)/length(y)
    1-sum(y==fit)/length(y)

    ## If you wanted to use the test set to compute the Misclassification Error
    ## the following code to use is below:

    test<-read.csv("2016AESTest.csv", header=TRUE)
    head(test)
    tail(test)

    y_test <- as.factor(test[,c(10)])
    head(y_test)
    x_test <- test[,c(4:9)]
    head(x)

    fit_test <-knn(x,x_test,y, k = k_param)
    sum(y_test==fit_test)/length(y_test)
    1-sum(y_test==fit_test)/length(y_test)
    fit_test

    ## The following produces the test set with the prediction in a .csv file
    df = data.frame(x_test, y_test, fit_test)
    write.csv(df, file = "predictAES2016KNN.csv")


