# Miscellaneous Function

__keywords:__ ALFA, miscellaneous functions

Most of the data handling, statistics, visualization, and machine learning commands in Alfarvis require reference variables, row and column labels, etc. for generating useful results. Here, we summarize different commands that could be used to handle these supporting variables. 

## **OUTLINE**
1. [Ground truth / Reference](https://github.com/alfarvis/ALFA/wiki/Miscellaneous-Functions#H1)
2. [Row labels](https://github.com/alfarvis/ALFA/wiki/Miscellaneous-Functions#H2)
3. [Concatenate arrays](https://github.com/alfarvis/ALFA/wiki/Miscellaneous-Functions#H3)

<h2 id="H1"> 1. Ground truth / Reference </h2> 
Supervised machine learning algorithms as well as a lot of statistical and visualization commands require a reference variable. For example, in tumor analysis, the reference variable could be whether the tumor is benign or malignant. The reference variables are mostly categorical variables as discussed in [data filtering](https://github.com/alfarvis/ALFA/wiki/Filter-Data). 

Here is an example of its usage. Please refer to the machine learning [tutorials](https://github.com/alfarvis/ALFA/wiki/Machine-Learning) for more use cases. 

        load cancer data set
        set ground truth to tumor diagnosis OR
        set reference to rumor diagnosis OR
        set gt to tumor diagnosis OR
        
This can be followed by machine learning code: 

        train support vector machine on the cancer dataset
        save model as svm1
        load test data set
        run svm1 on the test data set 


<h2 id="H2"> 2. Row Labels </h2> 
Sometimes we require all the observations in our dataset to have row labels. These are especially useful when running statistics. For example, if I have a dataset of IMDB ratings of all the movies that were ever made and I want to identify the movie with the highest rating, I can use Alfarvis and row labels as follows:

         load movie dataset
         set row label to movie names 
         find the maximum imdb rating

This will return the value of the maximum imdb rating and also the corresponding movie name (as it is our row label). 

**NOTE**: You can also write `setrl`,`row labels`, etc. as long as it unambiguous for ALFA to resolve your intent. 

<h2 id="H3"> 3. Concatenate arrays </h2> 