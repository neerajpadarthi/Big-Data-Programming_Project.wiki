Model Training 

We have followed the below process in order to train our Sentiment ML Model.
Step:1 Importing the Necessary libraries
Step:2 Processing the Data
Step:3 Initializing the Model Variables/Dividing the dat/Fit and Validate the model

Step:1 

•	We have used the below libraries to build our ML model which are as follows 
o	Pandas (For accessing the tweets, in order to manipulate and do analysis on tweets)
o	Numpy (For performing the array operations on Pandas DF)
o	Glob (For reading the multiple dataframes from a location)
o	RE (For cleaning the data using the regex)
o	Textblob (For identifying the polarity score of tweets)
o	Sklearn.model_selection (For dividing the data into test/train)
o	sklearn.feature_extraction.text (For using the TFIDF model)
o	Imported the Sklearn’s LogisticRegression, DecisionTreeClassifier, RandomForestClassifier and GradientBoostingClassifier to build various ML Models and the check the accuracy and to choose a best model.
o	Imported sklearn.metrics accuracy_score and confusion_matrix to check the accuracy and f1score for the above models.
o	Joblib (For dumping and loading the trained TFIDF and ML models)

Step:2 

•	We have loaded all the files into one single DF using the GLOB library.
•	As tweets are free text, we just verified the percentage of non-alpha tweets which came around 6%.
•	We have used a function in order to clean the tweets. As we feeding the tweets to a ML model. We need to remove the unnecessary words from the tweets. Using regex we have implemented this approach.
•	Used the Textblob model in -order to get the polarity scores of the tweets and assigned to a new column in the pandas dataframe
•	 Created 2 new column in order to get the Sentiment score and description which is defined on the basis on the polarity score. If <=0 then we tagged it to the Negative sentiment and score to 0 whereas if it >0 we tagged it to the Positive sentiment and scores to 1




 Step:3

•	Using the test_train_split we have divided the data into train and test splits
•	Initialized the TFIDF vector and performed the fit and transformed in a single step on the train data.
•	We got the features for train features and test features separately into different variables from TFIDF
•	Initialized the LogisticRegression, DecisionTreeClassifier, RandomForestClassifier and GradientBoostingClassifier models
•	Created a pipeline structure with each of the model with respective for each hyperparameters
•	Now, we fitted the TFIDF train features for each of the classifier along with the sentiment description which has the positive and negative
•	Next we predicted the ML models on the test features
•	Observed the accuracy by all the models.
•	Now, we downloaded the TFIDF and ML model(LR) using the jsonlib library

