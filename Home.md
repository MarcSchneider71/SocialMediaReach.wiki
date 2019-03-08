# Module 1 Project
---
## Flatiron School - NYC
---
## Data Science Immersive - Jan 28th, 2019 Cohort
---
## Contributors - Marc Schneider, Rene Ventura and Derrick Lewis
---

The requirements of this project are to collect data 

Marc Schneider, Rene Ventura and Derrick Lewis collaborated on this project 




What were we looking for
- What we have = core between feature tests

What we tried: 

1 AS is. 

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