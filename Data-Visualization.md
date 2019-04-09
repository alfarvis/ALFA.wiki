# Data visualization

__keywords:__ ALFA, visualization

## **OUTLINE**
1. [Line plot](#H1)
2. [Pie chart](#H2)
3. [Histogram](#H3)
4. [Bar plot](#H4)
5. [Box plot](#H5)
6. [Violin plot](#H6)
7. [Scatter plot](#H7)
8. [Multi-scatter plot](#H8)
9. [Relationship heatmap](#H9)
10. [Correlation map](#H10)

**Note**: All the figures are editable. Once a figure is plot, a menu will appear on the right side of the GUI to manually modify different plot parameters.

**Command Syntax**: You can use any command as long as it contains enough information to unambiguously identify user's intentions. For example if we want to create a pie chart, any of the following commands will work:
        
        plot pie chart
        pie 
        pie plot
        pie graph 
 
We are going to illustrate each of the visualization functions on the following example dataset

|Label|Column1|Column2|
|---------|------|----------|
| Group1 | 250 | 54 | 
| Group1 | 350 | 27 | 
| Group1 | 234 | 25 |
| Group1 | 223 | 36 |
| Group1 | 210 | 45 |
| Group2 | 45 | 220 |
| Group2 | 35 | 300  |
| Group2 | 25 | 400 | 
| Group2 | 33 | 620 |
| Group2 | 27 | 270 |


<h2 id="H1"> 1. Line plot </h2>

Line plot plots two variables against each other connected by a line segment. 
The figure below shows a line plot corresponding to column1.

![Figure 1](https://github.com/alfarvis/ALFA/blob/master/figures/example_line_plot.png?raw=true)



<h2 id="H2"> 2. Pie chart </h2>

A pie chart is a visualization technique used to visualize the numerical portion for different quantities. The arc length or the angle for each group is directly proportional to the quantity represented. For a categorical variable, a pie chart can be used to visualize the number of observations corresponding to each category.

For our example dataset, consider column1. If we divide the data into two groups (values greater than 30 and less than 30), the pie chart would look as follows:

![Figure 2](https://github.com/alfarvis/ALFA/blob/master/figures/example_pie_chart.png?raw=true)

<h2 id="H3"> 3. Histogram </h2>

A histogram plot is used to visualize the distribution of data points for different variables in the dataset.

The figure below shows the histogram for our dataset with label as our reference/ground_truth

![Figure 3](https://github.com/alfarvis/ALFA/blob/master/figures/example_histogram_plot_2.png?raw=true)

<h2 id="H4"> 4. Bar plot </h2>

A bar plot is used to visualize and compare the distribution of different variables in terms of their mean and standard deviation. A bar plot can also be used to visualize the distribution of the same variable across multiple categories by setting the categorical variable as your reference. 

The figure below shows the bar graph for our dataset with label as our reference/ground_truth

![Figure 4](https://github.com/alfarvis/ALFA/blob/master/figures/example_bar_plot.png?raw=true)

<h2 id="H5"> 5. Box plot </h2>

A box plot is used to visualize and compare the distribution of different variables in terms of their median and the interquartile range. 

The figure below shows the box plot for our dataset with label as our reference/ground_truth

![Figure 5](https://github.com/alfarvis/ALFA/blob/master/figures/example_box_plot.png?raw=true)

<h2 id="H6"> 6. Violin plot </h2>

A violin plot is used to visualize and compare the actual distribution of different variables. 

The figure below shows the box plot for our dataset with label as our reference/ground_truth

![Figure 6](https://github.com/alfarvis/ALFA/blob/master/figures/example_violin_plot.png?raw=true)

<h2 id="H7"> 7. Scatter plot </h2>

A scatter plot is used to visualize the relationship between two variables. The scatterplot can be further modified to add the trend line or the data distribution plots to the figure. The ground truth can be further visualized by adding a color scale to the points on the scatterplot.

The figure below shows the scatterplot for our dataset with label as our reference/ground_truth

![Figure 7](https://github.com/alfarvis/ALFA/blob/master/figures/example_scatter_plot.png?raw=true)

<h2 id="H8"> 8. Multi-scatter plot </h2>

A multi-scatter plot is used to visualize the relationship between multiple variables. All the features
The figure below shows the multi-scatterplot for our dataset with label as our reference/ground_truth

![Figure 8](https://github.com/alfarvis/ALFA/blob/master/figures/example_multi_scatter_plot.png?raw=true)

<h2 id="H9"> 9. Relationship heatmap </h2>

A comparative heatmap is similar to a scatterplot except that it plots the relationship in the form of a heatmap instead of a scatter plot and is only used to visualization relationship between categorical variables.

<h2 id="H10"> 8. Correlation plot </h2>

A correlation plot visualizes the correlation coefficient between multiple variables and displays it in the form of a color coded matrix. An example correlation map for our dataset is shown below:

![Figure 10](https://github.com/alfarvis/ALFA/blob/master/figures/example_correlation_plot.png?raw=true)