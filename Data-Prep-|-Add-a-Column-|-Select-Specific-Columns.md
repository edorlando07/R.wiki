    setwd("C:/Users/alfred.orlando/Desktop/Ed Files/Files/Data Mining/DecisionTree")
    getwd()

    train<-read.csv("TitanicTrain.csv", header=TRUE)
    head(train)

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
     y <- as.factor(train[,2])
     head(y)
     x <- train[,c(3, 5:8, 10:12)]  ## Selects specific columns
     head(x)