# Data visualization

__keywords:__ ALFA, visualization

## **OUTLINE**
1. [t-test](#H1)
2. [ROC analysis ](#H2)
3. [Correlation](#H3)

<h2 id="H1"> 1. t-test </h2>

ALFA currently supports t-test for hypothesis testing. The t-test function would require the ground truth or the reference variable be set. The syntax of t-test is very flexible and here is a non-exhaustive set of commands that will work:

        p value of [variable(s)/dataset]
        t test of [variable(s)/dataset]
        ttest of [variable(s)/dataset]        

ALFA currently does not support nonparametric hypothesis testing techniques such as WIlkoxon ranksum test. 

<h2 id="H2"> 2. ROC analysis </h2>

The ROC analysis refers to the receiver operating characteristic (ROC) curve analysis that is used to find the univariate predictive capability of each variable. It used the area under the curve (AUC) to determine the predictive power of a particular variable. here is a non-exhaustive set of commands that can be used to invoke this function:

        auc of [variable(s)/dataset]
        roc of [variable(s)/dataset]

<h2 id="H10"> 8. Correlation </h2>

A correlation plot visualizes the correlation coefficient between multiple variables and displays it in the form of a color coded matrix. An example correlation map for our dataset is shown below:

![Figure 10](https://github.com/alfarvis/ALFA/blob/master/figures/example_correlation_plot.png?raw=true)
