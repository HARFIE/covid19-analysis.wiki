# Introduction

In the Matlab analysis we reached a point where we wanted to perform an extrapolation to either predict when the 70% of the population was going to be vaccinated or when the active cases were going to drop to 0. The Matlab extrapolation technique we were using wasn't very satisfiable and due to our interest in Machine Learning we decided to start developing a model to help us make those predictions.

# First Problem

We first decided to make a model to predict the next day active cases increase based on previous values for the daily active cases increase. 
We decided to try the Linear Regression which consists in the learning linear parameters for a line function. 
For instances it's known that the usual line equation is 'y = mx + b' which consists in a constant plus a coeficient times a variable. This can be extrapolated to not only one variable (x) but to multiple variables xi, becaming the following function: ' y = m1x1 + m2x2 + m3x3 + ...+ mixi + b'. The Linear Regression learns the 'mi' parameters and the 'b' parameter.

The variables 'xi' we provided were past values of the daily active cases increase, and the 'y' was the future value of the daily increase. We also have to take into account that the Linear Regression is a Supervised Learning model, which means that the training is made with known outputs, hence the importance of having a y defined. When training a Supervised Learning model it's important to have a Training and a Test set, we used the most recent 25% of the data to the Test set. 

To sum up the last information we provide here an example. 
Imagine we have an array of 100 values (values = daily active cases increase values), first we need to acquire our input variables and expected output, so, for instances, we used the previous 2 values, besides the actual value, which means that the initial array we had, will be transformed into a 2D array with shape (100,3), where in each line we would have the actual value and the 2 previous values. The previous values are acquired by making a copy of the actual values and shift them in order to have the values of the correct times in each line, similarly, the expected output is acquired, but instead of a past shift, a future shift is used and our dataset becames an array of shape (100, 4). In this dataset, we need to drop the first 2 rows and the last, due to the shifts performed, since for the firt row, we only have the actual value and not the 2 past values, and for the last row, we don't have the next future value for the expected output.

After this dataset building we end up with a dataset with shape (97, 4), from there we needed to split the dataset into Training and Test set, 25% of 97 is 24.25 which we round to 24 denoting the Test size, the remaining 97-24 = 73 values denote the Training size.

Then we train the model with the first 73 rows of the dataset, using the last column for the expected output. In the end of training we realized that we wanted to evaluate the model in two approaches, first for each Test row predict the next value and compare it with the last column, similarly to training but with no learning being performed, and then we wanted our model to start predicting, on it's own values for the next value, to this approach we gave the name Standalone.

The Standalone testing consisted in, for the first iteration give the dataset based values for predicting the next, then iteratively we would shift the previous input and update the actual value with the last predicted, meaning that after 3 iterations the model would be working on self generated values.

Due to the nature of the Standalone apprach, it's reasonable that the performance be worse than the usual dataset-based Test approach.

## Results

Our first meaningfull results are presented in the image below, where on the right shows in gray the training set, with green the Test expected values, with red the usual dataset-based Test approach predicted values and with blue the Standalone approach predicted values. In the same colors but lighter, horizontal lines refering to each sets means are perfomed, which we conclude that the Standalone extrapolation, for a far away future converges to the mean, which is not a so worse method comparing with the linear extrapolation from the Matlab.

On the left we show the Mean Squared Error(MSE) evolution along the days since started extrapolating(or predicting values in the test set time), for each of the Testing approaches and for the mean lines of the 'expected', 'Trained' and 'All' values. At the end of the extrapolating we show a bar plot denoting the final MSE for each group.
The MSEs are calculated refering to the 'expected' values, in the green, gray and orange lines is calculated the MSE if the predicted values were repectively always the mean of  'expected', 'Trained' and 'All' values.

In this tests we considered 3 variables, the **target shift** which configured the future distance of the target, the **N_Lag** which is the number of variables, besides the actual value, to use as input and the **LLAG** which configures the temporal distance between two input variables.
In this test we used Target shift = 1 day, N_Lag = 7 variables and LLAG = 1 day, in sum, we used the previous week to predict the next day values.


![Extrapolation](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/Extrapolation(%20NLAG7_LLAG1).png)

## Three Variable Test

To further study the implications of the three variables in the final responde, we trained several machines with different input variables, with target shift varying between the 1 and 35, the N_Lag bwtween 1 and 35 and the LLAG between 1 and 5, resulting in 35*35*5  = 6125 models, where, due to the cuts in the dataset due to the different variables values, the cuts to the dataset size varied from 1+1*1  = 2 to 35 + 35*5= 210.
From the results we rounded the resulted MSEs to 3 decimals, after dividing by 10^6 , and we showed the following histograms for the models which achieved the lowest MSE.
We conclude that the LLAG and the Target shift didn't have much importance, opposingly to the N_LAG variable.

Note: This histograms are performed by a built_in method of the pandas library in python, which is responsible for the x misplaced columns in the LLAG histogram, although the conclusion drawn from it is insensible to that misplacement.

![MSE Histogram](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/Extrapolation(MSE_NLAG_LLAG_TLAG).png)

To solidify our conclusions we performed another type of vizualization in form of a 3D scatter plot with different marker sizes and colors.The Z-axis denotes the MSE of the predicted values, the X-axis the N_Lags variable, and the Y-axis the LLAG variable, where the target shift variable is encoded in the marker size and color, the lower the target shift bigger and more red the marker is, where if the target shift is bigger, the marker will became smaller and more green.
We can si that for the same N_Lag every LLAG achieves the same MSE, and the same goes for the target shift as every marker seems to be a circle with a red countour, in reality thay are markers placed on top of each other resulting in those type of markers.

![MSE Scatter](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/NLAGSxLLAGxTLAG.png)

## Final tests (incomplete)

Concluding that the LLAG and Target shift were irrelevant we attributed the values of 1 day for each since it also gives a friendly interpretation.
with those variables fixed we wanted to see the actual differences in the plots with the increase of the N_Lags.

In the picture below we can see that the different responses of the Standalone approach (Blue lines) and compare it with it's expected values(Green Lines). On the beggining of the lines there's present bars representing the MSE for each N_LAGS test, **the bars don't represent he actual MSE values** since they are scaled down so that the lines variations are still visible, but the comparisons between MSE bars are still valid, meaning that if a bar e lower than other, the real MSE will also be lower.

![3D NLAGS Plot](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/NlagsxDaysxDACI.png)

We con denote that with the increase o the N_LAGS variable not only the variations along the blue line appear, but the the length of the lines start to decrease. We can also estimate that the lowest MSE is present between 50 and 60 value for N_LAGS variable.


## Conclusions

1. As expected further we go in the extrapolation less reliable the extrapolation becomes. 
1. Our training set is almost the data regarding the year 2020, and the test set is nearly only the data regarding the year 2021, and the awareness and reliability of the data is greater in the year 2021, so one could make the extreme conclusion that the model is being trained on 'bad data' to predict 'good data' which is not how ML models work.
1. Furthermore, when extrapolating we need to have in mind that if something heappens in the past doesn't mean it will heappen the same way in the future, although we can try to estimate it.
1. Right now the vaccination rate, which controls in a certain way the daily increase of active cases, is limited by the availability of vaccines, and we know that that limitation will be lifted with the time, but "the model doesn't know that".
1. With more data we have more training data and with it more accurate the model should be.
1. In the future might be needed to ignore some initial data due to the differences in behaviour from the beggining to now, many variable changed and we might not be comparing the same things, it's as if we had a farm and we were planting carrots, after a few months we switched from carrots to potatoes, we change the soiled, the luminosity conditions and the fertilizer used but we kept the record of how many vegetable we harvest every day from the farm, and we trained a model to predict how many vegetables will be harvested the next day. We trained it with data when carrots were planted, and now we want to test it comparing with data relative to the potatoes and all the new changes incorporated.
1. More variables might be usefull to add as input, such as obits per day or month of the year(since in the winter the covid seems to be "stronger").


