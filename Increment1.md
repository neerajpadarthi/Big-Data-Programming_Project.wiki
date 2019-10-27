![](https://github.com/neerajpadarthi/Big-Data-Programming_Project/blob/master/Documentation/Architecture.png)

Initially, We have created an account in Twitter Developers API. From the provided API tokens and credentials we downloaded the tweets using the Spark Streaming application. Our project has a Client/Server kind of model where we got tweets using the Tweepy PY library which acted as the Server stage of our application. Now, we have utilized the Spark Streaming application to send the request and on the success, the application would receive the tweets from the server on a window-based model.

Once the client receives the tweets on a windowing based model then we will be mainly performing two operations. Firstly on the stream data, we would show the sentiment of each tweet that is streamed. Secondly, we would be storing the tweets into HIVE after performing a few transformations on the tweets. After storing the data we would be building a model by training on the historic tweets. Once, the model is trained we run the model on real-time tweets and predict the sentiment. The next stage of our project is to compare the scores provided by the model and the direct sentiment scores on the tweets. It also identifies the major keyword factors for a tweet to be categorized into positive or negative sentiment.
      
Tag Count

* The above graph describes the top 10 tags which have a number of counts during the window frame. So we can clearly see that the tags which are #WordSeries and #FootBall has more number of tweets. 
 

Positive vs Negative Tweets 

* We have used the decision rule-based model, to segregate the tweets which would fall under the positive and negative sentiments. We have taken a set of words that would mainly separate the tweets. So, we can clearly say that negative tweets are more than positive tweets.

Cricket Vs Football 

* The above graph describes the game tweets which has more number of counts during the window frame. So we can clearly see that there number of tweets for the football game is more.


Email 

* We have extracted the URL's from the tweets and performed the count on these URLs. So the above table displays the distinct URLs present in the tweets during the time frame
    
