**CS5590_Python-MachineLearning - DEEP LEARNING LAB 1**

**Name: DEVENDER SARDA**

**SSO ID: dspc8**

**UMKC Student ID: 16243492**

**Class ID: 45**

***

**Objective**

The following assignment focus on to make one familiar with python machine learning.

**Configuration**

JetBrains PyCharm and Python 3.6.4

**Task 1**

Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis*.

Some examples are:

a.In the report provide convincible explanations about the difference of logisticregression and Linear Discriminant Analysis.

b.You can also pick dataset of your own.

***

a. Explanations: 

Both of the analysis method used when dependent variable is a categorical variable.

Discriminant Analysis can be applied to the situation when dependent variable had two or more category/groups and these categories/groups should be mutually exclusive.
For example: We can predict people will vote for NDA or UPA on the basis of array of predictors like Age,Caste,Gender,Education etc. Essentially LDA is optimal (and often markedly more efficient) if the predictors are multivariate Gaussian.  

In logistic regression analysis, dependent variable should be dichotomous and its probability or odds will be modeled based on the combination of predictors. It makes weaker assumptions about the predictors and is in this sense semi-parametric. It also performs better when class probabilities are skewed.

***

[Task1 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task1.png)

![Task1 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task1.png)

[Task1 - Output](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task1_Output.png)

![Task1 - Output](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task1_Output.png)

***

**Task 2**

Implement Support Vector Machineclassification, 

1)Choose one of the dataset using the datasets features in the scikit-learn

2)Load the dataset

3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)

4)Apply SVC with Linear kernel

5)Apply SVC with RBF kernel

6)Report the accuracy of the model on both models separately and report their differences if there is

7)Report your view how can you increase the accuracy and which kernel is the best for your dataset and why

***

[Task2 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task2.png)

![Task2 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task2.png)

[Task2 - Output](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task2_Output.png)

![Task2 - Output](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task2_Output.png)

***

**Task 3**

Write a program  Take an Inputfile. Use the simple approach below to summarize a text file:-Read the file-Using Lemmatization, apply lemmatization on the words-Apply the bigram on the text-Calculate the word frequency (bi-gram frequency) of the words(bi-grams)-Choose top fivebi-gramsthat has been repeated most-Go through the original text that you had in the file-Find all the sentences with those most repeated bi-grams-Extract those sentences and concatenate

***

[Task3_1 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_1.png)

![Task3_1 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_1.png)

[Task3_2 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_2.png)

![Task3_2 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_2.png)

[Task3 - Output-1](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_Output.png)

![Task3 - Output-1](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_Output.png)

[Task3 - Output-2](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_Output_1.png)

![Task3 - Output-2](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task3_Output_1.png)


***

**Task 4**

Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change

***

[Task4 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task4.png)

![Task4 - Code Snippet](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task4.png)

[Task4 - Output](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task4_Output.png)

![Task4 - Output](https://github.com/DevenderSarda/CS5590_Python-MachineLearning/blob/master/Lab%203/Documentation/Task4_Output.png)

***