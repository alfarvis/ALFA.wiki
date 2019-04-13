# Classification

__keywords:__ ALFA, classification, classifier

## **OUTLINE**
1. [Load a classification model](#H1)
2. [Train a classifier](#H2)
3. [Test/Run a classifier](#H3)
4. [k-fold cross validation](#H4)
5. [Find the best classifier](#H6)
5. [Find top predictors](#H6)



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

<h2 id="H3"> 1. Load a classification model </h2>

