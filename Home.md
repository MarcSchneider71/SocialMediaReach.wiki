# Module 2 Project
---
## Flatiron School - NYC
---
## Data Science Immersive - Jan 28th, 2019 Cohort
---
## Contributors - [Marc Schneider](https://github.com/MarcSchneider71), [Rene Ventrura](https://github.com/rvent) and [Derrick Lewis](https://github.com/lewi0332)
---

The requirements of this project are to collect data, store them in either a Pandas dataframe or database, conduct exploratory analysis, and conduct a hypothesis testing using the linear models.

Marc Schneider, Rene Ventura and Derrick Lewis collaborated on this project. 

# True Reach Estimator

We have been asked to build a predictive model that will estimate the reach of an instagram post. This data is accessible through the business api but in Q1 2018 Instagram blocked influencer marketing teams from this endpoint. We are able to collect a sample of this data to see if there working correlations between currently public data and the true reach/impressions that was previously available.

Data: the CSV we have contains one year of data from 5,000 Influencer Level Instagram users. Influencer level indicates that these users are intending their channel to viewed as valuable content medium for advertisers.  

### The goal:

Given the now lack of reach and impression data points create an accurate estimate of each posts reach and impressions using just the now public information of follower count, number of likes, and number of comments. The ideal would be as accurate as possible, but a 10% range will work for the business.

### Preliminary effort

To get started we need to import data from a csv file and add column headers to the file. For this model we will use the pandas library in python to take advantage of the built in methods of cleaning data and building a regression model. After creating a DataFrame object in pandas we examine the data to determine how a model could be built. We first look to see if our variables have any usable correlation to the reach. Then we test to see if these variables are too correlated to each other. 

### Variable correlation:

1. Create Scatter plots of each variable against the reach variable to see if there is an obvious correlation in the data. 

![likes to reach correlation ](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_likes_correlation.png?raw=true)
![followers to reach correlation](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_followers_correlation.png?raw=true)
![comments to reach correlation](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_comments_correlation.png?raw=true)

Our plots show outliers and noise in our data. We will use this to set conditions on the data to eliminate outliers

2. Test and create a view to check if our independent variables are correlated to each other. Should any two variables be too directly correlated, we will need to throw one out. 

![correlation test of features](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_feature_correlation.png?raw=true)

![heat map of correlation of features](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_initial_feature_correlation.png?raw=true)

3. Interactions

![Scatter plot of our three features](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_interactions.png?raw=true)


--- 

## Trial 1 - Minimal cleaning of outliers. 

In this first pass pass we will perform some minimal cleaning of the data to remove outliers and attempt to fit a multi-variable regression line. 

* We attempt to clean the data by removing values with zero and extremely large occurrences
* Create a regression model on our variables to determine the effectiveness of the data so far
* Use the regression model to check for accuracy in the prediction
* Use the regression model to plot an interaction chart to see if our features will work together to predict
* Summarize our findings and suggest next steps if unsucessful

<center>

    | R^2 |  Feature | Coefficient | P-Value |
    |---|---|---|---|
    | .507| Intercept  | -1380.14 | 0 |  
    | | followers | 0.0033 | 0 |
    | |  likes |  9.4501 | 0 |
    | |  comments | -6.1339 | 0|

</center>

![prediction histogram for initial trial](https://github.com/MarcSchneider71/SocialMediaReach/blob/master/graph_images/01_predict_hist.png?raw=true)

2. Transform. 

3. Label Encoding

4. Group-by 

5. Fewer features 

6. Curvilinear regression on Comments

7. Box Cox 

What didn't work? 

More exploration: 
- Outliers are more complicated than previously imagined. 
- It isn't a particular variable that is an outlier, but when a un-normal combination of variables are presented

Remove outliers by Ratio: 
- Understand that this technique may not be ideal, but in this instance our data is not naturally occurring. Instagram's algorithm artificially suppresses or boosts posts skewing our input data.  
- Test for combinations of variable ratios that would not be logical (1mil followers, 10 likes). 
- Remove rations symmetrically and uniformly from all three features to maintain even variability.

Grouping user by influence.
-Understand that our large users and small users have very different results and group them
- Create more accurate predictions with groups.

Results: 
- far more accurate and within reason to a useful tool to the client. 
- Caveat of understanding that the client will also understand that inputing obvious outlier cases will not garner a normal prediction. 

Future: 
- Both users and followers act differently by age, gender, geo-region and many other variables. To make this model more accurate we could attempt to add these public variables into the model. 