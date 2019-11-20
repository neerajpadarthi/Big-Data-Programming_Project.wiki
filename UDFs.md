## Saving and Loading the Streaming Data:

Using Spark Streaming Context, we are collecting the tweets for every 20 seconds and saving it into a local folder with the following options: coalesce=1, which will store the data in a single file; headers=true, store the file with headers . Once we collected the enough tweets to train a model, we are merging all the csv files  using Glob and loading the merged file into Spark SQL context and creating hive external tables. We collected around 50k tweets. On this data, we used TextBlob to predict sentiment for each tweet and with this data we are training a  machine learning model to predict sentiment on sports context.

## User Defined Functions:

We created three UDF’s they are for,
* Data Cleaning – Removing junk characters like smileys, other language characters etc which may affect the performance of the ML model to be trained.
* TextBlob Prediction – This UDF will take tweet as a parameter and will call TextBlob function with the tweet, the TextBlob will provide sentiment polarity for the tweet. We made a threshold of 0 i.e. if polarity is less than 0 then the sentiment is ‘Negative’ otherwise ‘Positive’.
* Model Prediction – Once we trained a ML model we are storing the trained ML model into a folder using jsonlib. In this UDF we are loading the model using jsonlib and predicting sentiment for a tweet and returning the sentiment.
