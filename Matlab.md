# Introduction

Each of the functions receive as input a Table, a list of the column names of the Table, and a figure number, although some of the functions might receive adicional inputs.

It's recommended that for each function an unique figure number is given in order to not replace previous plots.


# Region Plots
The Region Plots have 4 plots in a square grid, where the first on the left represent the _Relative_ modality, the top right the _Nominal_, the bottom left the _ObitRelative_ and finnaly the bottom right the _CureRelative_.

![Region Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/RegionPlots.png)

## Nominal Modality
The Nominal modality is a raw representation of the _data.csv_ confirmed cases column per time. 
Where we can see that the North (arsnorte) has the highest number of confirmed cases.

## Relative Modality
The Relative modality was born due to the conclusions extracted from the Nominal modality, although the North has the highest number of confirmed cases it's also one region with the most population, so instead of showing a plot with the flat numbers of the confirmed cases, the percentage of the population confirmed cases are used in the plot. 

As mentioned in ![Home Page](https://github.com/HARFIE/covid19-analysis/wiki) the population number in each region is obtained from census 2011.

In the new graph we can now see that Lisboa Veja and Tejo region has higher percentage of cases than in the North Region.

## Obit Modality
This modality shows the percentage evolution of the deaths of confirmed covid pacients.
The Figure shows that the most relative mortality is present in the Alentejo and Center Region, although, from the Nominal and Relative modality, we see that those regions have low confirmed cases, which tells us that in that region although there are very few cases those are the most deadly.

## Cure Modality
This modality is not very relyable, since most of the data in the table is filled with NaNs, however it's prepared to to show as a permilage of cured cases with respect to the confirmed cases.


# Sex Plots
The Sex Plots are shown to check if either the males of females were catching more or less Covid than the opposite sex. It's composed by two modalities 1) _Relative_ Modality and 2) _Nominal_ Modality




# Age Plots

# Sintoms Plots