# Descriptive Statistics

__keywords:__ ALFA, summary statistics, descriptive statistics

## 1. Basic statistics

You can find usual statistics such as mean, median and standard deviation of any of the arrays by just giving the command name and the array name. For example, you can compute mean of an array as

    load tumor data
    mean of id

**Alfa will figure out what you are trying to do as long as the instructions are unambiguous**

If you ask for the mean of non-numeric data, Alfa will fail to execute the command. All the statistics commands can be listed using `list statistics commands.` 

## 2. Summary Statistics

Alfa also provides a `summary` command that computes the basic statistics of a data file. 
This can either take a bunch of arrays or the complete dataframe/dataset as an input. The summary command calculates the basic statistics for each of the variables provided and displays the result in a tabular format. 

Example:

        load tumor data
        summary statistics of tumor data

Alternatively, you can also provide the following command: 

        summary statistics of area perimeter and texture of the tumor data





 

