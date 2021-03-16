# Welcome to the covid19-analysis wiki!

Versão em Inglês [aqui](Home).

## Ficheiro de Dados
Os seguintes ficheiros foram obtidos no dia 11/03/2021 de https://github.com/dssg-pt/covid19pt-data:
1. data.csv
1. data_concelhos.csv **(brevemente)**
1. data_concelhos_14dias.csv **(brevemente)**
1. data_concelhos_incidencia.csv **(brevemente)**
1. data_concelhos_new.csv **(brevemente)**
1. vacinas.csv **(brevemente)**

*Nota - Se pretender analizar estes dados por conta própria, é recomendado consultar o link apresentado previamente pois contém informação detalhada sobre os valores das tabelas e sobre as suas colunas.

## O ficheiro POP.mat contém alguns valores sobre a população em Portugal.
1. Por região, de acordo com o census de 2011 - https://pt.wikipedia.org/wiki/Lista_de_regi%C3%B5es_portuguesas_ordenadas_por_popula%C3%A7%C3%A3o
1. Por sexo, de acordo com o census de 2011 - https://www.pordata.pt/Portugal/Popula%C3%A7%C3%A3o+residente++m%C3%A9dia+anual+total+e+por+sexo-6

## O ficheiro IDADES.mat contém outros valores sobre a população em Portugal
1. Quantos homens por faixa etária (décadas) - https://www.pordata.pt/Portugal/Popula%c3%a7%c3%a3o+residente+do+sexo+masculino++segundo+os+Censos+total+e+por+grupo+et%c3%a1rio+++-4
1. Quantas mulheres por faixa etária (décadas) - https://www.pordata.pt/Portugal/Popula%c3%a7%c3%a3o+residente+do+sexo+feminino+segundo+os+Censos+total+e+por+grupo+et%c3%a1rio+++-3 

***

## Matlab

Os scripts de Matlab atualmente cobrem a análise dos ficheiros  _data.csv_ e _vacinas.csv_ .
As as funções referentes ao ficheiro _data.csv_ atualmente disponiveis que geram figuras são as seguintes:

1. Region Plots - Desenha o gráfico do numero de casos confirmados por região ao longo do tempo da pandemia. Mais informação [aqui](Matlab-PT#Region-Plots).
1. Sex Plots - Desenha o gráfico do numero de casos confirmados por sexo ao longo do tempo da pandemia. Mais informação [aqui](Matlab-PT#Sex-Plots).
1. Age Plots - Desenha o gráfico do numero de casos confirmados por faixa etária e idade ao longo do tempo da pandemia. Mais informação [aqui](Matlab-PT#Age-Plots).
1. Sintoms Plots - Desenha o gráfico do numero de casos confirmados que reportaram um certo sintoma ao longo do tempo da pandemia. Mais informação [aqui](Matlab-PT#Symptoms-Plots).
1. General Plots - Desenha o gráfico do numero de casos confirmados de um ponto de vista mais geral. Mais informação [aqui](Matlab-PT#General-Plots).

As as funções referentes ao ficheiro _vacinas.csv_ atualmente disponiveis que geram figuras são as seguintes:

1. Vaccine Plots - Desenha o grafico do número de vacinas administradas ao longo do tempo. Mais informação [aqui](Matlab-PT#VaccinePlots).

## Python 

Os scripts de Python foram os primeiros scripts feitos neste projeto, mas, visto que queriamos desenvolver o nosso conhecimento no Matlab, estamos a focarmo-nos na modalidade de Matlab. No entanto pretendemos continuar esta modalidade mais tarde.
O código está construido para desenhar o grafico com o numero casos confirmados por regiao com o Eixo do X no formato de data.