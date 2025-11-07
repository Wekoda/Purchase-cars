# MÓDULO 39 - Exercício - Aplicando XGBoost

## Descrição do Projeto

Este projeto consiste na aplicação do algoritmo de *Gradient Boosting* (XGBoost) para modelar a propensão de compra de carros por clientes, utilizando um conjunto de dados conhecido no contexto de Machine Learning. O foco é realizar o tratamento dos dados, treinar um classificador XGBoost, avaliar sua performance e identificar as variáveis mais relevantes para a previsão.

## Objetivo

O objetivo principal é treinar e avaliar um modelo de Machine Learning (XGBoost) para classificar se um cliente comprará ou não um carro, a partir de suas características demográficas e financeiras.

## Tecnologias e Bibliotecas Utilizadas

O projeto foi desenvolvido em Python e utiliza as seguintes bibliotecas:

* `pandas`: Para manipulação e análise de dados.
* `xgboost`: Para a implementação do modelo XGBoost.
* `sklearn.model_selection`: Para a divisão dos dados em treino e teste.
* `sklearn.metrics`: Para avaliação do desempenho do modelo (acurácia, relatório de classificação e matriz de confusão).
* `sklearn.preprocessing`: Para codificação de variáveis categóricas (`LabelEncoder`).
* `matplotlib.pyplot` e `seaborn`: Para visualização (importadas para análise exploratória).

## Base de Dados

O conjunto de dados utilizado é o `CARRO_CLIENTES.csv`, que contém as seguintes colunas:

* `User ID` (Removida no pré-processamento)
* `Gender` (Gênero)
* `Age` (Idade)
* `AnnualSalary` (Salário Anual)
* `Purchased` (Variável Alvo: 1 = Comprou, 0 = Não Comprou)

## Pré-processamento de Dados

As seguintes etapas de pré-processamento foram realizadas:

1.  **Verificação de Dados Nulos:** Não foram encontrados dados faltantes na base.
2.  **Exclusão de Coluna:** A coluna `User ID` foi removida por ser um identificador e não ter relevância para o modelo preditivo.
3.  **Codificação de Variáveis:** A variável categórica `Gender` foi convertida em numérica utilizando `LabelEncoder`.
4.  **Divisão em Treino e Teste:** Os dados foram divididos na proporção 75% para treino (750 linhas) e 25% para teste (250 linhas), utilizando `stratify` na variável alvo para manter a proporção das classes.

## Resultados da Modelagem (XGBoost)

O modelo *XGBClassifier* foi treinado com `max_depth=5` e `learning_rate=0.1` e avaliado no conjunto de teste.

### Performance do Modelo

O modelo alcançou uma alta performance:

| Métrica | Valor |
| :--- | :--- |
| **Acurácia** | 0.9160 |

#### Relatório de Classificação (com Threshold = 0.5)

| Classe | Precisão | Recall | F1-Score | Suporte |
| :--- | :--- | :--- | :--- | :--- |
| Não Comprou (0) | 0.93 | 0.93 | 0.93 | 150 |
| Comprou (1) | 0.89 | 0.90 | 0.90 | 100 |

### Importância das Variáveis (*Feature Importance*)

A importância das variáveis (baseada em 'gain' ou ganho) mostra quais *features* mais contribuíram para a construção das árvores de decisão:

| Feature | Importance (Gain) |
| :--- | :--- |
| Age | 0.5870|
| AnnualSalary | 0.3336|
| Gender | 0.0793|

As variáveis `Age` (Idade) e `AnnualSalary` (Salário Anual) são as mais determinantes para a propensão de compra, com `Age` sendo a mais impactante.
