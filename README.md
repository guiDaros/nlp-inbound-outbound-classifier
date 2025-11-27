# My First ML Project

#### This is my first small project trying out some Machine Learning stuff. I just wanted to see how the basic flow works and get a feel for working with real data. <br> I used a dataset of customer support tweets and trained a simple model to predict whether a message is inbound (from the customer) or not.<br> Nothing fancy, just learning.

### Why I Did This? 
##### I wanted to understand the basics:
- load data → process it → train a model → see the results.

### What the Code Does

1. Loads the CSV file
2. Splits the text and labels
3. Turns the text into numbers using TF-IDF
4. Trains a Logistic Regression model
5. Prints the classification report