# Introduction to Data Science

We have designed a series of tutorials covering different concepts of data science. 

Before beginning the tutorials, download the following datasets
1. [IPL Cricket dataset](https://www.kaggle.com/manasgarg/ipl/download/FGlDWQtuT2fCbpK6ETbr%2Fversions%2FzWlokBmvake1NNe0l9Tx%2Ffiles%2Fdeliveries.csv?datasetVersionNumber=1)
2. [Breast cancer dataset](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data/download/sZAHVX74GzL8DkikkBxh%2Fversions%2FYKMwG6P7QgYwcBBhHi0D%2Ffiles%2Fdata.csv?datasetVersionNumber=1)
3. [IRIS dataset](https://www.kaggle.com/uciml/iris/download/umHgwHOc1rVrZFPql37U%2Fversions%2F4B2ilf6XKC65wEayon4D%2Ffiles%2FIris.csv?datasetVersionNumber=1)

## Tutorial 1: Data Exploration
Data exploration deals with techniques used to get some useful insights from the input data and generally make sense of the data. Some of the commonly used techniques for data exploration comprise data filtering, statistics, and visualization.

### Basic Analysis 
Consider the IPL Cricket dataset. I want to look at MS Dhoni's records and calculate the following:
1. Average 
2. Strike rate
3. Highest score
4. Lowest score
5. Total runs scored 

 
Here is an example of basic data exploration of a batsman's records using ALFA

**Filter** the batsmen list to only get data corresponding to **MS Dhoni**.

    batsman contains dhoni
    set filter

Let's get some insight into MS Dhoni's records

**Average**

    set reference to match.id # This will set our reference to match ids, so that we calculate stats per match
    groupwise sum of batsman.runs  # This command will calculate runs scored in each match
    save as groupwiseSumRuns # Save the result from previous command in the variable: groupwiseSumRuns
    mean of groupwiseSumRuns

**Strike rate**

    mean of batsman.runs

**Highest score**

    max of groupwiseSumRuns

**Lowest score**

    min of groupwiseSumRuns

**Total runs scored**

    sum of groupwiseSumRuns

_**Assignment 1.1**_
Calculate these statistics for 3 other batsmen

_**Assignment 1.2**_
What other statistical metrics can be computed for a batsman? 

_**Assignment 1.3**_
Calculate the following statistics for any bowler
* Number of wickets taken
* Average
* Strike rate

_**Assignment 1.4**_
Calculate the following statistics for a batsman vs. bowler
* Number of runs scored
* Average
* Strike rate
(HINT: Filter both bowler and the batsman)






    

