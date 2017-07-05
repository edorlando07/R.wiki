    ## Random Forests averages many trees which are
    ## constructed with some amount of randomness
    ## One way to create random forests is to grow
    ## decision trees top down but at each terminal
    ## node consider only a random subset of attributes
    ## for splitting instead of all the data.

    ## Accuracy for this data set is about 65 to 66%

    ## More information can be found at (minute 7)
    ## https://www.youtube.com/watch?v=-tWS0tN8sW0&index=11&list=PL5D491B8B4645288E
    ## You must install randomForecast()

    setwd("C:/Users/alfred.orlando/Desktop/AES 2017 Study/ClassificationPredictions")
    getwd()

    library(randomForest)
    train<-read.csv("2015AESTrain.csv", header=TRUE)
    head(train)
    tail(train)

    y <- as.factor(train[,10])
    head(y)
    x <- train[,c(4:9)]
    head(x)

    fit <- randomForest(x,y)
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
    write.csv(df, file = "predictAES2016RandomForest.csv")