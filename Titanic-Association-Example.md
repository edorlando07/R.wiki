### The data for this example can be found at  
https://raw.githubusercontent.com/edorlando07/R/master/Titanic2017_06_19.csv  

### A good video reference for Association in R can be found at
https://www.youtube.com/watch?v=DQGJhZNhG4M


    ## if not done so.....   
    ## install.packages(Matrix) using Tools | Install Packages
    ## install.packages(arules) using Tools | Install Packages

    setwd("C:/Users/ed.orlando07/Desktop/DataScience/AssociationWithR")
    data <- read.csv("Titanic2017_06_19.csv", header = T)

    ## For apriori itemsets, the data must me converted into factors before the
    ## association analysis can begin. # This code allows numbers to be loaded as 
    ## factors versus numerical variables. Factors are categorical variables that 
    ## are super useful in summary statistics, plots, and regressions. They basically 
    ## act like dummy variables that R codes for you. 
    data <- data.frame(sapply(data,as.factor))

    sapply(data, class)
    attach(data)

    library(arules)

    rules = apriori(data)
    inspect(rules)

    ## The code below allows you change the minimum requirements
    ## on the Assoication analysis as well as change the rhs to 
    ## equal certain variables eg. Survived = 0 or 1.
    ## It also allows you to sort by lift | support | confidence.
    rulesV2 <- apriori(data, parameter = list(minlen=2, supp=0.05, conf=0.8), appearance = list(rhs=c("Survived=0", 
    "Survived=1"), default="lhs"), control = list(verbose=F))

    rules.sorted <- sort(rulesV2, by="lift")
    inspect(rules.sorted)

    write(rules.sorted, file = "TitanicV3Output.csv", sep = ",")

