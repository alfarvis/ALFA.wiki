# Classification

__keywords:__ ALFA, classification, classifier

## **OUTLINE**
1. [Load a classification model](#H1)
2. [Train a classifier](#H2)
3. [Test/Run a classifier](#H3)
4. [k-fold cross validation](#H4)
5. [Find the best classifier](#H6)
6. [Find top predictors](#H6)



<h2 id="H1"> 1. Load a classification model </h2>
 This command basically loads a classifier and the supporting libraries into Alfarvis. 
Currently supported classifiers include

  * Support Vector Machines (SVMs)
  * Random Forest (RF)
  * Decision Trees (DT)
  * Logistic Regression (LR)


To load a model simply type one of the following commands 

        load SVM 
        import RF 
        import decision trees 

Once loaded, the classifier parameters would be displayed in an editable panel to the right of the ALFA GUI. These could be edited and saved as per user preferences. 

<h2 id="H2"> 2. Train a classifier </h2>

Once a classifier is loaded, we can train the classifier on a **dataset** or a **set of variables**.
To train the classifier, simply type either of the following commands. 

        train [classifier name] on the [dataset]
        train [classifier name] on [variable1] [variable2] and so on

<h2 id="H3"> 3. Test/Run a classifier </h2>

The trained classifier can be run on a new test dataset by using one of the following commands.

        run [trained classifier model] on the [dataset]
        train [trained classifier model] on [variable1] [variable2] and so on

<h2 id="H4"> 4. k-fold cross validation </h2>

A classification algorithm can be evaluated on a dataset using leave-one-out or k-fold cross validation as well using either of the following commands.

        k fold cross validation using [classifier name] on the [dataset]
        leave one out cross validation using [classifier name] on the [dataset]

Once the command is run, an editable panel would pop-up on the right side of the GUI allowing the user to select a desired k value. 

<h2 id="H5"> 5. Find the best classifier </h2>

A set of classification algorithms can be evaluated on a dataset using k-fold cross validation to identify the best algorithm for that particular dataset. 

        Find the best classifier among [classifier1] [classifier2] and [classifier3] on the [dataset]


<h2 id="H6"> 6. Find the top predictors </h2>

The top predictors that produce the best classification result on a particular dataset can be identified using the following command: 

        Find the best predictors from the [dataset]

**Note**: The commands shown in the examples are only representative commands. Different syntax and commands can also be used as long as they are unambiguous and clearly communicates the user intent. 

