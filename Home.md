# **Census Income – A Classification Approach**

## **The problem to solve:**

Many questions posed are binary i.e. answerable by either a Yes or No, e.g. _"Will this customer default on their loan"_, _“Will this customer buy a certain product”_, _“Will this student pass their final exam”_. To answer these questions, binary classification methods are used. These are statistical methods used to separate and classify new data points.  

Using data extracted from the US Census, the aim of this Capstone Project is to build a classification model to answer the following research question:  

_“Based on a respondent’s demographics, do they earn (i) less than or equal to $50k per annum, or (ii) in excess of $50k per annum”._  

## **Why do this work:**

As outlined in the previous section, this is a highly transferable predictive modelling approach, which can be applied in diverse fields ranging from (i) **Financial:** Credit Risk to (ii) **Marketing:** Customer Relationship Management (CRM) to (iii) **Medical:** Patient Outcome, to name but a few.  

## **Data Source:**  

The data is extracted from the 1994 US Census & is provided courtesy of the UCI repository: https://archive.ics.uci.edu/ml/datasets/Census+Income  

## **Outline Approach:**
1. Data wrangling tools will be used to manipulate the raw data into a useable format.
1. In preparation for our modelling approach, the data will be randomly sampled into two groups: training & test data (70% and 30% respectively).
1. Support Vector Machine (SVM), which is comprised of a set of supervised learning methods will be implemented, which will learn from the data and classify the data. 
1. Implement K-folds cross validation to determine parameters of our classification model.
1. While the SVM model will be built using the train data, the quality of the resulting model will be evaluated using the test data.  

## **The Deliverables**  

* R-Code used in the project (documented on GitHub).
* A final paper explaining the problem, approach and findings.
* A slide deck for the project or a blog post for Springboard’s technical blog.
