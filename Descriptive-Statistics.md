# Descriptive Statistics

__keywords:__ ALFA, summary statistics, descriptive statistics, groupwise

## **OUTLINE**
1. [Filter names/strings](https://github.com/alfarvis/ALFA/wiki/Filter-Data#H1)
2. [Top/Bottom value filtering](https://github.com/alfarvis/ALFA/wiki/Filter-Data#H2)
3. [`greater than`,`>`,`less than`,`<`,`between`...](https://github.com/alfarvis/ALFA/wiki/Filter-Data#H3)

<h2 id="H1"> 1. Basic statistics </h2>

You can find usual statistics such as mean, median and standard deviation of any of the arrays by just giving the command name and the array name. For example, you can compute mean of an array as

    load tumor data
    mean of id

**Alfa will figure out what you are trying to do as long as the instructions are unambiguous**

If you ask for the mean of non-numeric data, Alfa will fail to execute the command. All the statistics commands can be listed using `list statistics commands.` 

<h2 id="H2">2. Summary Statistics </h2>

Alfa also provides a `summary` command that computes the basic statistics of a data file. 
This can either take a bunch of arrays or the complete dataframe/dataset as an input. The summary command calculates the basic statistics for each of the variables provided and displays the result in a tabular format. 

Example:

        load tumor data
        summary statistics of tumor data

Alternatively, you can also provide the following command: 

        summary statistics of area perimeter and texture of the tumor data

<h2 id="H3">3. Groupwise Statistics </h2>

Groupwise statistics are useful to look at statistics of a variable based on a certain reference. For example, I want to look at the tumor area statistics for benign and malignant tumors, I can use groupwise statistics as follows:

        load tumor data
        set reference to tumor type [benign or malignant]
        groupwise mean of area

This will give me a tabular result with mean area values corresponding to each tumor type.

Groupwise statistics can also be done to summarize the data.

Example:

        load tumor data
        set reference to tumor type [benign or malignant]
        groupwise summary of tumor data 





 

