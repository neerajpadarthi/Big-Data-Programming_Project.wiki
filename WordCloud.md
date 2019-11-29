## Word Cloud 

* We have categorized the tweets to be positive or negative tweets by using the data visualization technique called Word Cloud.
* Basically it represents the text data in which the size of each word indicates its frequency or its importance of the word.
* It is used to highlight the words in that category which are dominant.
* The process followed is we have imported the library which is word Cloud and Stopwords and initialized it.
* We have created a function called word cloud which takes the 2 parameters called source and stop words.
* Here source is the keywords that categorize the tweets based on it and stopwords are the list of words which are passed to this model, by this, we avoid the unimportant words from the model.
* We are creating dynamic Dataframe on the parameters passed, if for an instant positive and stop words yes is passed. Now, the data frame is created on this basis and passed to the model which given as the list of parameters to this model.
* If positive is passed then the White background is selected whereas the Black background is selected when it is negative as the parameter passed.
* We can define the image width and height along with the stopwords listed to the model.
* Stop words used are co, https, hey, hello and school which clearly does not segregate the tweets to be positive or negative tweets and it not the most import features as well.
* Major words for tweets to be positive are Football, Golf, King, High, Madrid
* Major Words for tweets to be negative are United, Hockey, quit, Pleasantville, cards
* We also fit the data using the random forest classifier which has an attribute called feature_importances_. This model fetches the importance of each word which is a score.
* By using this we can see the most important features and least important features for this model.
* Important features are football, rt, good, live, win
* Least important features are aa, aarod, aahmad, aalac, accept  

![](https://github.com/neerajpadarthi/Big-Data-Programming_Project/blob/master/Documentation/1.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_Project/blob/master/Documentation/2.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_Project/blob/master/Documentation/3.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_Project/blob/master/Documentation/4.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_Project/blob/master/Documentation/5.png)