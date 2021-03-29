# Welcome to the covid19-analysis wiki!

Portuguese Version [here](Home-PT).

## Data Files
The following files were retrieved from https://github.com/dssg-pt/covid19pt-data on 11/03/2021:
1. data.csv
1. data_concelhos.csv **(coming soon)**
1. data_concelhos_14dias.csv **(coming soon)**
1. data_concelhos_incidencia.csv **(coming soon)**
1. data_concelhos_new.csv **(coming soon)**
1. vacinas.csv 
1.vacinas_detailed.csv **(coming soon)**

*Note - If you intend to analyse this data by yourself please refeer to the github link above, as it has a detailed description of the table values and columns.

## POP.mat file contains some of the population values in Portugal
1. Per region accordingly to census 2011 - https://pt.wikipedia.org/wiki/Lista_de_regi%C3%B5es_portuguesas_ordenadas_por_popula%C3%A7%C3%A3o
1. Per Sex accordingly to census 2011 - https://www.pordata.pt/Portugal/Popula%C3%A7%C3%A3o+residente++m%C3%A9dia+anual+total+e+por+sexo-6

## IDADES.mat file contain other values of the population in Portugal
1.How many males are there per decade (age) - https://www.pordata.pt/Portugal/Popula%c3%a7%c3%a3o+residente+do+sexo+masculino++segundo+os+Censos+total+e+por+grupo+et%c3%a1rio+++-4
1. How many females are there per decade (age) - https://www.pordata.pt/Portugal/Popula%c3%a7%c3%a3o+residente+do+sexo+feminino+segundo+os+Censos+total+e+por+grupo+et%c3%a1rio+++-3 

***

## Matlab

The matlab scrips currently cover the analysis of the _data.csv_ and _vacinas.csv_ file.
The currently available functions that generate figures from the _data.csv_ file are the following:

1. Region Plots - Plots the number covid confirmed cases per Region. More info [here](Matlab#Region-Plots).
1. Sex Plots - Plots the number covid confirmed cases in each sex. More info [here](Matlab#Sex-Plots).
1. Age Plots - Plots the number covid confirmed cases in each age decade and sex. More info [here](Matlab#Age-Plots).
1. Symptoms Plots - Plots the number covid pacients that report a certain symptom. More info [here](Matlab#Symptoms-Plots).
1. General Plots - Plots the number covid confirmed cases from a general view. More info [here](Matlab#General-Plots).

The currently available functions that generate figures from the _vacinas.csv_ file are the following:
1. Vaccine Plots - Plots the number of vaccines administered along the time. More info [here](Matlab#VaccinePlots).

## Python 

The python scripts were the first scripts made in this project, but since we wanted to developed our matlab skills, we started focusing on the Matlab modality until we wanted to apply an extrapolation technique which the ones we were using in Matlab wasn't satisfiable enough, due to that we started developing a Machine Learning model to perform extrapolation.
More details about the extrapolation model implementation can be found [here](Python).







