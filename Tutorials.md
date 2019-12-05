# Tutorial 1: Data Exploration
Data exploration deals with techniques used to get some useful insights from the input data and generally make sense of the data. Some of the commonly used techniques for data exploration comprise data filtering, statistics, and visualization.

Before beginning the tutorials, download the following datasets
1. [IPL Cricket dataset](https://www.kaggle.com/manasgarg/ipl/download/FGlDWQtuT2fCbpK6ETbr%2Fversions%2FzWlokBmvake1NNe0l9Tx%2Ffiles%2Fdeliveries.csv?datasetVersionNumber=1)
2. [Breast cancer dataset](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data/download/sZAHVX74GzL8DkikkBxh%2Fversions%2FYKMwG6P7QgYwcBBhHi0D%2Ffiles%2Fdata.csv?datasetVersionNumber=1)
3. [IRIS dataset](https://www.kaggle.com/uciml/iris/download/umHgwHOc1rVrZFPql37U%2Fversions%2F4B2ilf6XKC65wEayon4D%2Ffiles%2FIris.csv?datasetVersionNumber=1)

## Preliminary Statistical Analysis 
Review the [data analytics wiki](https://github.com/alfarvis/ALFA/wiki/Data-Analytics) to review different visualization capabilities of ALFA. 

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

## Visualization
Visualization comprises of a range of techniques that allow you to visualize the distribution and intrinsic patterns of various features as well their relationships with one another and the final outcome. 
Review the [visualization wiki](https://github.com/alfarvis/ALFA/wiki/Data-Visualization) to review different visualization capabilities of ALFA. 

It is very important identify the visualization technique useful for different tasks.

For example, **which visualization technique should be used to visualize the frequency of different kinds of dismissals for MS Dhoni?**

_**Ans. Histogram or pie chart**_

Usage: `histogram of dismissal.kind`

***

Consider the breast cancer dataset. As a refresher, this dataset consists of different features describing the characteristics of cell nuclei present in the image and the goal is predict benign vs. malignant tumor using these features. 

Let us look at different exploratory scenarios and see which visualization techniques would help with each of the scenarios.
    
1. Visualize distribution of feature, say area

   **Histogram**
2. Compare the distribution of a feature for the two categories (benign and malignant)

   **Bar plot, Violin plot, Box plot.**
3. Visualize the relationship between two features, say area and perimeter

   **Scatterplot**
4. Visualization relationships between multiple features

   **Correlation, Multiscatterplot**

Try each of these different visualization techniques and understand how they work. 

## ALFA Notebooks

Here is a list of ALFA notebooks demonstrating different exploratory techniques across all the three datasets. 
1. [IPL Cricket dataset]
2. [Breast cancer dataset](https://alfarvis.github.io/ALFA/notebooks/wiki_bcdataset_eda.html) 
3. [IRIS dataset]


