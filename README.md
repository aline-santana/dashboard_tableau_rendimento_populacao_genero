# 📊 Análise Comparativa Rendimento x População x Gênero no Brasil de 2010 a 2020 – Tableau

O projeto apresenta um dashboard interativo desenvolvido no **Tableau**, para análise comparativa dos rendimentos tributados, apresentados na declaração de imposto de renda dos anos de 2010 a 2020, filtrados por gênero. Acrescido neste projeto temos o tamanho da população brasileira também dividida por gênero, que compreende os anos de 2010 e 2020. 
Os dados foram obtidos nos sites da Receita Federal e do IBGE respectivamente. 
O objetivo desse projeto é dar luz a distribuição da renda brasileira e tamanho da população dividida por gênero, verificando assim se esta distribuição é realizada de forma equitativa.

<img width="1365" height="699" alt="Rendimento x População x Genero 2010 a 2020" src="https://github.com/user-attachments/assets/712e8f82-4311-4c27-83a0-bbfd78f901dc" />

## ⚙️Funcionalidades

- Indicadores divididos por gênero em todos os gráficos e na tabela, para melhor comparação **distribuição renda x população**. 
- Visão consolidada em **números** do tamanho da população.
- Gráficos de **barras** com cores distinguindo os gêneros. 
- Gráfico de **barras** referente ao tamanho da população representado em **percentual**.
- Gráficos de **barras** referente ao rendimento da população desenvolvidos em **valores (R$) e percentual (%)** para melhor entendimento da distribuição de renda por gênero.
- Distribuição de renda e da população disposta ao longo dos anos.

## 🏷️ Indicadores

- Total dos indicadores **rendimento e população** apresentados anualmente.
- Percentual aplicado no projeto para análise comparativa. 
- Comparação gráfica de valores de **distribuição de renda e distribuição populacional** por gênero.

## 🤖 Tecnologia utilizada

- Microsoft Excel
- Tabelas dinâmicas
- Formatação condicional
- Tableau
- Controles visuais (barras e tabela)
- Layout corporativo

## 🧼 Limpeza dos dados

1 – Arquivo *“Gênero e Tipo de Declaração (dados originais).csv”*:
- 1.1	- Apenas as colunas **’Ano Calendário, Gênero, Tipo de Declaração, Rendimentos Tributáveis e Rendimentos Tributação Exclusiva’** permaneceram na planilha. As demais colunas foram excluídas.
- 1.2	– As linhas que compreendem os anos de 2007 a 2009 foram excluídas da planilha.
- 1.3	- Na coluna **'Gênero'** foram alterados os seguintes textos: **"Feminino substituído pra Mulher" e "Masculino substituído para Homem"**.
- 1.4	– Uma coluna foi criada nomeada de **‘Total’**, que soma valores das colunas **‘Rendimentos Tributáveis e Rendimentos Tributação Exclusiva’**.
- 1.5	– Criou-se uma tabela dinâmica chamada **‘Rendimento’** com as seguintes colunas: **‘Ano, Homem, Mulher e Total Geral’**.
- 1.6	– Na tabela dinâmica foram acrescidas colunas com a descrição **‘FEM (%), MAS (%), TOTAL (%)’** que converteu os valores apresentados nas colunas **’Homem, Mulher e Total Geral’** em **porcentagem**.

2	– Arquivo *”Censo 2010 sexo e região.csv”*:
- 2.1	– Neste arquivo selecionamos apenas o valor total consolidado separado por gênero **’Homem e Mulher’**.
- 2.2 - As demais informações foram excluídas.
- 2.3	– Criação de novas colunas com os valores da planilha atualizada em **porcentagem**. 

3	– Arquivo *”Censo 2022 População por sexo.csv”*:
- 3.1	– A coluna **‘Recorte Geográfico’** foi excluída, permanecendo apenas as colunas **‘Sexo e População (pessoas)’**.
- 3.2	 - Criação de novas colunas com os valores da planilha atualizada em **porcentagem**. 

## 📈 Dashboard

- Foram desenvolvidos **gráficos de barras** referente a valores de rendimento por gênero em **reais e porcentagem**.
- Uma **tabela** foi inserida para visualização do total da população em **números**.
- Um **gráfico de barras** foi desenvolvido para apresentar o total da população em **porcentagem**.

## 🟰 Resultado esperado

- Visualização da distribuição de renda brasileira organizada por gênero dos últimos dez anos.
- Visualização da distribuição da população por gênero dos anos de 2010 e 2022.
- Comparar como a renda da população brasileira está distribuída por gênero, a fim de verificar o nível de desigualdade desta distribuição. 
