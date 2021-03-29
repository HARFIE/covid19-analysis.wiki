Portuguese Version [here](Matlab-PT).

# Introduction

Each of the functions receive as input a Table, a list of the column names of the Table, and a figure number, although some of the functions might receive adicional inputs.

It's recommended that for each function an unique figure number is given in order to not replace previous plots.

# Region Plots
The Region Plots have 4 plots in a square grid, where the first on the left represent the _Relative_ modality, the top right the _Nominal_, the bottom left the _ObitRelative_ and finnaly the bottom right the _CureRelative_.

![Region Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/RegionPlots.png)

## Nominal Modality-RP
The Nominal modality is a raw representation of the _data.csv_ confirmed cases column per time. 
Where we can see that the North (arsnorte) has the highest number of confirmed cases.

## Relative Modality-RP
The Relative modality was born due to the conclusions extracted from the Nominal modality, although the North has the highest number of confirmed cases it's also one region with the most population, so instead of showing a plot with the flat numbers of the confirmed cases, the percentage of the population confirmed cases are used in the plot. 

As mentioned in [Home Page](Home#Data-Files) the population number in each region is obtained from census 2011.

In the new graph we can now see that Lisboa and Vale do Tejo region has higher percentage of cases than in the North Region.

## Obit Relative Modality-RP
This modality shows the percentage evolution of the deaths of confirmed covid pacients.
The Figure shows that the most relative mortality is currently present in the Alentejo and Center Region, although, from the Nominal and Relative modality, we see that those regions have low confirmed cases, which tells us that in that region although there are very few cases those are the most deadly, but not with a big disparity in comparison to the initial mortality in the North. Nonetheless, the overall behaviour is the mortality droping.

## Cure Relative Modality-RP
This modality is not very relyable, since most of the data in the table is filled with NaNs, however it's prepared to to show as a permilage of cured cases with respect to the confirmed cases.


# Sex Plots
The Sex Plots are shown to check if either the males of females were catching more or less Covid than the opposite sex. It's composed by three modalities 1) _Relative_ Modality, 2) _Nominal_ Modality and 3) _ObitRelative_ Modality

![Sex Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/SexPlots.png)

## Nominal Modality-SP
Similar to [Region Plots](##Nominal-Modality-RP), it's shown on the top right a plot representing the confirmed cases for male and female individuals along the time of the pandemic.

From this graph we conclude that the females are currently more infected with Covid-19.

## Relative Modality-SP
Similar to [Region Plots](##Relative-Modality-RP), we thought that it probably there were different numbers of females and males, however we didn't know how significant was that difference, so a plot with the percentage of the confirmed cases per total individuals of each sex was generated on the top left.

Accordingly to the graph is confirmed that the females are currently more infected with Covid-19, although it's not by far and we consider the difference insignificant.

## Obit Relative Modality-SP
Similar to [Region Plots](##Obit-Relative-Modality-RP), we plot the obit percentage of the confirmed cases for each sex, on the bottom left part of the figure, where in the begining the females had a higher relative mortality difference than males in comparison to the most recent difference.
Nonetheless the overall behaviour is the drop of the mortality.


# Age Plots
The Age Plots are shown to evaluate wich age group is more common to have confirmed cases. The data in _data.csv_ is discriminated not only by age group but also by sex. This figure has 3 modalities, 1) _Relative_ Modality, 2) _Nominal_ Modality and 3) _ObitRelative_ Modality.

![Age Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/AgePlots.png)

## Nominal Modality-AP
Similar to [Region Plots](##Nominal-Modality-RP), it's shown on the top right a plot representing the confirmed cases for each age group and sex of the individuals along the time of the pandemic.

We only show the highest 6 lines, and we can see that in this graph the group with the highest confirmed cases are the females between 40-49, followed by females between 50-59 and finnaly followed by females from to 20-29, and interestingly the males from 20-29 have closer confirmed cases to the females from the same age group, than the males from 80+ to the females from the same age group, that might be due to the different total number of people with 80+ between female and male, and the similarities between both sexes in younger age groups.

## Relative Modality-AP 
Similar to [Region Plots](##Relative-Modality-RP), we represent the previous plot as a percentage of each group confirmed cases. We have to make notice that the source we retrieve the total number of person in each group only had the age group discriminated until 75 and the rest is grouped as 75+, furthermore the age group step is 5 years instead of 10. Due to this reason the number of people from 70-79 and 80+ are not a 100% reliable number as it's an estimated number, to achieve it, we picked the total number of people 75+ divide it by two and assigned one half to the age group between 70-79(summing up with the number of people from the source age group between 70-75), and the other half to the age group 80+.

This being said, from the graph we conclude that the age group more affected by covid19 are the oldest groups, as expected and confirmed by the news even though those groups are the ones that are not 100% reliable, and for the rest of the groups, thay all have similar percentages of confirmed cases.
It's noticeable the discrepancy between the females and males with 80+ years old of about 5%.


## Obit Relative Modality-SP
Similar to [Region Plots](##Obit-Relative-Modality-RP), we plot the percentage of deaths of each group, on the bottom left of the figure. We can see that most of the deaths are in the 80+ group, where the others are almost insignificant in comparison, which justifies the urgency in treating seniors first.


# Symptoms Plots
There are a lot of people that might seem a little hypochondriac, in the sense that any symptom drives them crazy. Since we have the data of the sympthoms reported by Covid pacients, we decided to analyse how preocupied we must be with each of the symptoms.

![Symptoms Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/SymptomPlots.png)

From the graph, it seems that in the beggining of the pandemic there was a bit of confusion towards the symptoms, probably because the populations wasn't very informed about the desease, or the data wasn't being saved as often or as seriuously as it was since April 2020 till August 2020, from that point forward there are no data in the table regarding the sympthoms.

# General Plots
This Plots also have 4 modalities, 1) _Relative_ Modality, 2) _Nominal_ Modality, 3) Obit Modality and 4) Cured Modality. It represents the data regarding the total confirmed cases.

![General Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/GeneralPlots.png)

## Nominal Modality-GP
Similar to [Region Plots](##Nominal-Modality-RP),on the top right we see the plot of the cured cases along the time of the pandemy.

It can be concluded that the confirmed cases seems to be estagnating in the 800 K people, with the greatest rise from November to March, which either it means that the desease spread a lot, or more tests were being made, which would result in more confirmed cases without necessarilly having a lot more people infected.

## Relative Modality-GP
Similar to [Region Plots](##Relative-Modality-RP) we show on the top left the percentage of cured cases in relation to the total population, along the time of the pandemy.

The conclusion from this plot remains equal to the latter one [here](##Nominal-Modality-GP).

## Obit Relative Modality-GP
Similar to [Region Plots](##Obit-Relative-Modality-RP), we plot the percentage of deaths of the confirmed cases along the time of the pandemy.

Although in May of 2020 there's a maximum, when we compare it to the [Nominal Values Graph](Nominal-Modality-GP), we notice that there are not a lot of people infected, but a high part of them died, on the otherside, in March  2021, there are a lot more people infected, there is a higher flat number of deaths from people infected, but less deaths in a percentage point of view.

## Cure Relative Modality-GP
Similar to [Region Plots](##Cure-Relative-Modality-RP), we plot the percentage of infected people cured along the time.

From the plot we conclude that the we are gradually achieving higher percentage of cured cases.

# Vaccines Plots 
This Plots have three modalities, on the top right, we have the Nominal values of the vaccines admininstred, and on the top left we have the percentage of vaccines admininstred in relation to the total population, alongside with a linear extrapolation to estimate when the group immunity(70% of the population vaccinated) will be achieved. On the bottom we have a plot wich compares several methods to achieve the linear extrapolation.


![Vaccines Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/VaccinesPlots.png)


We call the attention to the the two previsions "doses1"- purple and "doses2"-red, since the 'doses' data is the sum of the first and second doses and it doesn't have a real meaning in the group immunity problem.

Accordingly to the graph on July 9, 2021, 70% of the population will be with the first vaccine dose admininstered, where the date to the 70% of the population receive the second dose is not visible in the time spectrum of the image.


We remind that this **previsions are acquired from a linear extrapolation**, which is **not ideal for this case**. Furthermore, currently the EU vaccination rate is limited by the number of available vaccines, and for that reason it's very possible that somewhere in a near future, more vaccines will be available, wich will speed up the vaccination and probably achieve the group immunity earlier than predicted.

To further understand why the linear interpolation used is not the best we provide here a simple explanetion. As seen in the graph this operation gives us values for points ahead of our data, if we have a value T for today, and a value Y for yesterday, to compute the value FT(Future Tomorrow) for Tomorrow, first we need to acquire the gradient by dividing the difference of known values by the time difference of the known points:

`Gradient = (T-Y) / (Today - Yesterday) ,  Today - Yesterday = 1 Day `

Then to achieve the value FT for Tomorrow:

'FT = T + Gradient * (Tomorrow-Today)'

So basically we apply the line equation 'y = mx + b', where we achieve the gradient m form the last two points. For a line with big oscilations the gradient will also vary a lot, and for that reason this type of extrapolation is not very reliable.

To tackle the high oscilations we can apply a low-pass filter, and a simple way to do that is to apply **Moving Averages**. We performed Moving Averages with a time window  of a Week, 2 Weeks, a Month, and then we applied the same linear extrapolation on those moving averages.

Even with this methods we weren't pleased with the results and further work is provided in [Python](Python).


# Active Plots
This plots have 3 modalities, where on the top left, it shows the nominal values of the active cases, on the top right the daily active cases variation, and below the Nominal values of the active cases with a linear estimation to when will the Nominal values of active cases be zero.

![Active Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/ActivePlots.png)

We remind, again, that the prevision is a linear extrapolation which is not ideal for this case as it has a lot of variations and a lot of variables on which the variations might depend on. 

With the conclusions drawn from [Vaccines Plots](##Vaccines Plots) regarding the extrapolation, we will focus the extrapolation in [Python](Python).


# Extra Funcionalities

## limitX
This function receives as input a figure handle, the Xmin and Xmax we intend to have as X-axis limits. Keep in mind that the usual graphs have the X-axis in the datetime format, so the Xmin and Xmax input must be a string in format of datetime.
In the _matlab.m_ file there is an array _figs_ which has a figure handle in each position, which can be used to pass the figure handle to the function.
