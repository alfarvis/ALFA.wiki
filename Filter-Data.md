# Filter Data

__keywords:__ ALFA, data filtering

Data filtering is one of the basic functionalities of any data science toolkit. This basically includes extracting something interesting/relevant information from the big dataset. Alfa provides a large number of different functionalities to filter and explore big datasets. Let's look at each of them in detail.

## 1. Filter names/strings (Command: `contains`)

This functionality allows users to filter datasets based on a string/substring present in a variable. This functionality also provides support for misspelt words. 
As an example, consider a sports dataset (e.g. cricket, tennis, soccer, etc.) given to us and we want to analyze stats of a particular player, say for example, MS Dhoni's stats in a cricketing dataset. We can do this in ALFA using the following sequence of commands. 

        load cricket
        batsman name contains dhoni

The following commands would also work

        batsman contains dhon
        batsman contains dhoi

The command is `contains` and it outputs a logical vector with 1s where the desired string or a substring is found in the search variables. 

Now, we can make this even more interesting. In order to use and apply this particular filter in all the subsequent analysis, use the command `set filter`. The usage is as follows:

        load cricket
        batsman contains dhoni
        set filter
        sum of runs scored
        mean of runs scored
        count matches played

The above set of commands filters the cricket dataset based on MS Dhoni and computes the total runs scored by Dhoni, his average and the number of matches played by him. 

**Note**: The filter can be cleared/disabled by typing `clear` or `clear filter`. 

## 2. Top/Bottom value filtering

Using the top and bottom filtering, the largest or smallest N values could be filtered out. This could be useful in many cases. For example, if we want to study tumors that are greater than a particular size, we can apply such filters of tumor size. Here is an example of its usage.

        load tumor data
        find 20 largest tumors OR find top 20 tumors 
        set filter
        [extract properties]

Similar commands: `top`,`bottom`,`largest`,`smallest`

## 3. Other filtering commands supported by ALFA: `greater than`,`>`,`less than`,`<`,...

Examples:

        area > 50
        perimeter < 10
        area <= 400

         




