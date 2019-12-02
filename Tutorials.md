# Introduction to Data Science

We have designed a series of tutorials covering different concepts of data science. 

Before beginning the tutorials, download the following datasets
1. [IPL Cricket dataset](https://www.kaggle.com/manasgarg/ipl/download/FGlDWQtuT2fCbpK6ETbr%2Fversions%2FzWlokBmvake1NNe0l9Tx%2Ffiles%2Fdeliveries.csv?datasetVersionNumber=1)
2. [Breast cancer dataset](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data/download/sZAHVX74GzL8DkikkBxh%2Fversions%2FYKMwG6P7QgYwcBBhHi0D%2Ffiles%2Fdata.csv?datasetVersionNumber=1)
3. [IRIS dataset](https://www.kaggle.com/uciml/iris/download/umHgwHOc1rVrZFPql37U%2Fversions%2F4B2ilf6XKC65wEayon4D%2Ffiles%2FIris.csv?datasetVersionNumber=1)

## Tutorial 1: Data Exploration
Data exploration deals with techniques used to get some useful insights from the input data and generally make sense of the data. Some of the commonly used techniques for data exploration comprise data filtering, statistics, and visualization.

Consider the IPL Cricket dataset. I want to look at MS Dhoni's records and find out his average, strike rate, his highest score, and other interesting insights from his record. 

Here is an example of basic data exploration of a batsman's records using ALFA

**Step1:** Filter my batsmen list to only get data corresponding to MS Dhoni.

    batsman contains dhoni
    set filter
