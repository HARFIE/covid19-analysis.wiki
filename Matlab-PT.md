Versão em Inglês [aqui](Matlab).

# Introdução

Cada uma das funções recebe como input uma Tabela, uma lista com o nome de cada coluna na Tabela e um numero de figura, no entanto algumas funções podem receber inputs adicionais.

É recomendado que para cada função seja utilizada um numero de figura unico, de modo a não reescrever gráficos antigos.

# Region Plots
Esta função desenha 4 gráficos numa grelha quadrada, onde o de cima á esquerda representa a modalidade _Relative_, o de cima á direita representa a modalidade _Nominal_, o de baixo á esquerda representa a _ObitRelative_ e finalmente o de baixo á direita representa a _CureRelative_.

![Region Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/RegionPlots.png)

## Nominal Modality-RP
Esta modalidade é a representação em bruto da coluna "confirmados" do ficheiro _data.csv_ ao longo do tempo.
A partir do gráfico conseguimos reparar que o norte tem o maior numero de casos confirmados.

## Relative Modality-RP

Esta modalidade foi criada devido ás conclusões anteriores, apesar do norte ter mais casos confirmados, é também uma região com bastante população, por isso em vez de desenhar o grafico de acordo com os numeros de casos confirmados, o grafico foi desenhado com base na percentagem de casos confirmados de uma regiao consoante a sua população.

Como mencionado na [Página Inicial](Home-PT#Ficheiros-de-Dados) o numero da população em cada região é obtido a partir do census de 2011.

No novo gráfico conseguimos ver que a região de Lisboa, Veja e Tejo tem a maior percentagem de casos confirmados, em vez de ser a região do norte.

## Obit Relative Modality-RP

Esta modalidade mostra a evolução da percentagem de mortes dos casos confirmados.
A figura mostra que maior mortalidade relativa está presente na região do Alentejo e Centro, embora, das modalidades _Nominal_ e _Relative_, conseguimos ver que essas regiões tem poucos casos confirmados,  que nos diz que naquelas regiões há poucos casos mas os que há sao mais mortais, no entanto essa mortalidade relativa é bastante menor em comparação ao pico de mortalidade no norte á volta de Maio de 2020. No geral conseguimos ver que as linhas estão a descer ou a manter se em niveis bastante baixos.

## Cure Relative Modality-RP

Esta modalidade não é muito fiável, visto que a maior parte dos dados da tabela referentes aos casos recuperados não são numeros (NaN), representando a ausencia destes dados na tabela. No entanto o código está preparado para mostrar a permilagem dos casos recuperados.

# Sex Plots
Esta função serve para verificar se os homens ou as mulheres estão a contrair Covid mais ou menos do que o outro. A função desenha uma figura com 2 modalidades: 1) Modalidade _Relative_ e 2) Modalidade _Nominal_.

![Sex Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/SexPlots.png)

## Nominal Modality-SP
Semelhantemente á função [Region Plots](##Nominal-Modality-RP), é mostrado, na direita, um gráfico representando o numero de casos confirmados para o sexo masculino e feminino ao longo do tempo da pandemia.

Deste gráfico podemos concluir que as mulheres estão atualmente mais infetadas com Covid-19.

## Relative Modality-SP
Semelhantemente á função [Region Plots](##Relative-Modality-RP), pensamos que muito provavelmente existe, em Portugal, diferente numero de mulheres e homens, no entanto não sabiamos se essa diferença seria significativa, então desenhamos um gráfico, na esquerda, com a percentagem de casos confirmados para cada um dos sexos.

De acordo com o gráfico, mantém se a conclusão anterior que as mulheres estao atualmente mais infetadas com Covid-19, apesar da diferença entre os dois não ser significativa.

## Obit Relative Modality-SP
Semelhantemente á função [Region Plots](##Obit-Relative-Modality-RP), desenhámos um gráfico com a pecentagem de obitos dos casos confirmados confirmados de cada sexo. Onde no inicio havia uma maior diferença de mortalidade relativa entre mulheres e homens, e num ponto mais recente a diferença já é menor.
Não obstante, o comportamento geral é a queda da mortalidade.

# Age Plots

Esta função visa a avaliar que faixa etária é mais comum ter mais casos confirmados. Os dados em _data.csv_ estão discriminados não só por grupo etário como também pelo sexo. A figura tem 2 modalidades: 1)_Relative_ e 2)_Nominal_.

![Age Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/AgePlots.png)

## Nominal Modality-AP
Semelhantemente á função [Region Plots](##Nominal-Modality-RP), é mostrado á direita um gráfico representando o numero de casos confirmados para cada faixa etária e sexo ao longo da pandemia.

Apenas mostramos as 6 linhas mais altas, e conseguimos ver que neste gráfico, o grupo com mais casos confirmados são as mulheres entre os 40 e 49 anos, seguidas pelas mulheres entre 50-59 e finalmente as mulheres entre 20-29. Interessantemente a linha dos homens entre 20-29 está mais perto das mulheres da mesma idade que os homens e mulheres com 80+ anos. Isto pode se dever á diferença do numero total de pessoas com 80+ do sexo masculino e feminino, e á semelhança entre os dois sexos do faixas etarias mais novas.

## Relative Modality-AP 
Semelhantemente á função [Region Plots](##Relative-Modality-RP), representamos o gráfico anterior como uma percentagem dos casos confirmados de cada grupo. Temos de notar que a fonte de onde obtemos os dados do numero total de cada grupo apenas tinha grupos etérios discriminados ate 75 sendo o resto agrupado como 75+ e o espaçamento entre cada grupo era de apenas 5 anos em vez de 10. Devido a esta razão o numero total de pessoas entre 70-79 e 80+ não é 100% fiável por ser um numero estimado, que para o obter pegamos no numero de pessoas com 75+ dividimos em 2 e pusemos uma metade no grupo etario 70-79 e a outra no grupo 80+.

Tendo isto dito, do gráfico concluimos que o grupo etário mais afetado pelo Covid-19 são os grupos mais velhos, como esperado e confirmado pelas noticias mesmo sendo estes grupos os que não são 100% fiáveis. Quanto ao resto dos grupos, tem todos percentagens semelhantes de casos confirmados.
É, no entanto, notável a discrepancia entre as mulheres e homens com 80+ anos de cerca de 5%.

## Obit Relative Modality-SP
Similar to [Region Plots](##Obit-Relative-Modality-RP), we plot the percentage of deaths of each group. We can see that most of the deaths are in the 80+ group, where the others are almost insignificant in comparison, which justifies the urgency in treating seniors first.

Semelhantemente á função [Region Plots](##Obit-Relative-Modality-RP), desenhámos um gráfico com a pecentagem de obitos dos casos confirmados confirmados de cada grupo. Conseguimos ver que a maior parte das mortes acontecem na faixa etária de pessoas com 80+ anos, justificando a urgencia em tratar as pessoas mais idosas.

# Symptoms Plots
Há bastantes pessoas que podem parecer um bocado hipocondriacas, no sentido que qualquer sintoma os faz panicar. Visto que temos dados sobre os sintomas reportados por pacientes com Covid, decidimos analizar o quão preocupados devemos estar com cada um dos sintomas.

![Symptoms Plots](https://github.com/HARFIE/covid19-analysis/blob/main/Figs/SymptomsPlots.png)

Do gráfico parece que no primeiro mês de pandemia houve um bocado de confusão em relação aos sintomas, talvez porque a população não estava muito informada sobre a doença, ou os dados nao estavam a ser guardados com a frequencia ou seriedade que foram a partir de Abril de 2020 até Agosto de 2020. A partir de Agosta de 2020 não há dados na tabela referentes aos sintomas.


# Funcionalidades Extra

## limitX

Esta função recebe como input um handle da figura, o Xmin e Xmax que queremos que a figura tenha como limites do eixo do X. Mantemos em mente que os graficos, no geral, tem o eixo dos X no formato de data, pelo que o Xmin e Xmax devem ser fornecidos como uma string nesse formato. 
No ficheiro _matlab.m_ tem um vetor _figs_ que contém em cada posição um handle da figura, que pode ser usado como input para a função.