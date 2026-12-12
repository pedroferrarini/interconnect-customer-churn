# Customer Churn Prediction | Interconnect

## Sobre o Projeto

Este projeto tem como objetivo desenvolver um modelo de Machine Learning capaz de identificar clientes com maior probabilidade de cancelar seus serviços (Customer Churn) na empresa de telecomunicações Interconnect.

A análise utiliza informações contratuais, demográficas e de utilização dos serviços para identificar padrões associados ao cancelamento. A partir desses dados, são avaliados diferentes algoritmos de classificação com o propósito de auxiliar a empresa na identificação antecipada de clientes em risco de saída.

O resultado poderá apoiar a equipe de marketing na elaboração de estratégias de retenção, como ofertas personalizadas, descontos e condições especiais, contribuindo para a redução da perda de clientes.

## Objetivos

- Realizar análise exploratória dos dados para identificar padrões relacionados ao cancelamento.
- Investigar características contratuais, financeiras e de utilização dos serviços.
- Preparar os dados para aplicação de algoritmos de Machine Learning.
- Desenvolver e comparar modelos de classificação.
- Identificar o modelo com melhor desempenho na previsão de cancelamentos.

## Base de Dados

O projeto utiliza quatro conjuntos de dados:

| Arquivo | Descrição |
|---|---|
| `contract.csv` | Informações contratuais, datas, cobranças e formas de pagamento. |
| `personal.csv` | Informações demográficas dos clientes. |
| `internet.csv` | Serviços de internet contratados e adicionais. |
| `phone.csv` | Informações relacionadas aos serviços de telefonia. |

### Base Consolidada

Após a integração dos quatro conjuntos de dados (`contract.csv`, `personal.csv`, `internet.csv` e `phone.csv`), foi construída a base de dados consolidada da Interconnect, reunindo informações pessoais, contratuais e de utilização dos serviços em uma única estrutura.

A base consolidada foi utilizada como ponto de partida para a análise exploratória dos dados (EDA) e para o desenvolvimento dos modelos de Machine Learning.

Após a integração, o conjunto de dados apresentou **7.043 registros e 21 colunas**.

As tabelas foram integradas por meio da coluna `customerID`, utilizando junções do tipo `left`.

### Variável-alvo

A variável `Churn` foi criada a partir da coluna `EndDate`:

- `0`: Cliente ativo, sem data de cancelamento registrada.
- `1`: Cliente que cancelou o serviço, com data de encerramento registrada.

Distribuição da variável-alvo:

| Situação | Clientes | Proporção |
|---|---:|---:|
| Ativos | 5.174 | 73,46% |
| Cancelados | 1.869 | 26,54% |
| **Total** | **7.043** | **100%** |

A distribuição demonstra um desbalanceamento entre as classes, aspecto considerado durante a preparação e avaliação dos modelos.

## Análise Exploratória dos Dados (EDA)

Durante a análise exploratória, foram investigadas as características dos clientes e sua relação com o cancelamento dos serviços.

### 1. Tipo de contrato

| Tipo de contrato | Taxa de cancelamento |
|---|---:|
| Mensal (Month-to-month) | 42,71% |
| Anual (One year) | 11,27% |
| Dois anos (Two year) | 2,83% |

Clientes com contratos mensais apresentaram uma taxa de cancelamento consideravelmente superior à dos clientes com contratos de maior duração.

### 2. Forma de pagamento

| Forma de pagamento | Taxa de cancelamento |
|---|---:|
| Electronic check | 45,29% |
| Mailed check | 19,11% |
| Bank transfer (automatic) | 16,71% |
| Credit card (automatic) | 15,24% |

O pagamento por cheque eletrônico apresentou a maior taxa de cancelamento entre as formas de pagamento analisadas.

### 3. Suporte técnico

| Suporte técnico | Taxa de cancelamento |
|---|---:|
| Sem suporte técnico | 41,64% |
| Com suporte técnico | 15,17% |

Os clientes sem suporte técnico apresentaram uma taxa de cancelamento significativamente maior.

### 4. Cobrança mensal

A comparação das cobranças mensais revelou diferenças entre os grupos:

| Situação | Média mensal |
|---|---:|
| Clientes ativos | US$ 61,27 |
| Clientes cancelados | US$ 74,44 |

Os clientes que cancelaram apresentavam uma cobrança mensal média superior à dos clientes ativos.

### 5. Tempo de permanência (Tenure)

Foi criada a variável `Tenure`, calculada a partir da diferença entre a data de referência (01/02/2020) e a data de início do contrato.

| Situação | Tempo médio de permanência |
|---|---:|
| Clientes ativos | 1.144 dias |
| Clientes cancelados | 624 dias |

Os clientes que cancelaram apresentaram menor tempo médio de relacionamento com a empresa.

### Conclusão da análise exploratória

Os resultados apontaram cinco características relevantes associadas ao cancelamento:

- Contratos mensais.
- Pagamento por cheque eletrônico.
- Ausência de suporte técnico.
- Cobranças mensais mais elevadas.
- Menor tempo de permanência na empresa.

Essas características foram consideradas na preparação dos dados e no desenvolvimento dos modelos preditivos.

## Preparação dos Dados

As principais atividades realizadas foram:

- Verificação de registros duplicados nas quatro tabelas.
- Identificação e tratamento de valores ausentes.
- Conversão das colunas de datas para o formato `datetime`.
- Conversão de `TotalCharges` para formato numérico.
- Criação da variável-alvo `Churn`.
- Integração dos conjuntos de dados por `customerID`.
- Criação da variável `Tenure`.
- Separação das variáveis numéricas e categóricas.
- Codificação das variáveis categóricas utilizando `pd.get_dummies()`.
- Alinhamento das colunas entre os conjuntos de treinamento, validação e teste.

Os valores ausentes nas variáveis relacionadas aos serviços de internet e telefonia foram tratados considerando a ausência de contratação desses serviços.

## Desenvolvimento dos Modelos

Foram avaliados quatro algoritmos de classificação:

| Algoritmo | Objetivo |
|---|---|
| Regressão Logística | Estabelecer um modelo inicial interpretável. |
| Árvore de Decisão | Identificar regras e padrões relacionados ao cancelamento. |
| Random Forest | Avaliar o desempenho de um conjunto de árvores de decisão. |
| LightGBM | Avaliar um algoritmo de Gradient Boosting com árvores de decisão. |

### Divisão dos dados

Os dados foram separados em três conjuntos:

- 60% para treinamento.
- 20% para validação.
- 20% para teste.

A divisão foi realizada em duas etapas, utilizando `train_test_split`.

Também foi utilizado `class_weight='balanced'` nos modelos de classificação que oferecem esse recurso, buscando lidar com o desbalanceamento das classes.

### Otimização de hiperparâmetros

Foram avaliadas diferentes configurações:

- Árvore de Decisão: profundidades entre 1 e 15.
- Random Forest: 50, 100, 150, 200 e 300 árvores.
- LightGBM: diferentes quantidades de árvores e profundidades, com taxa de aprendizado de 0,03.

A melhor configuração do LightGBM encontrada na validação utilizou 300 árvores e profundidade 3.

## Avaliação dos Modelos

A principal métrica escolhida foi o **F1-score**, com meta mínima de 0,60.

Essa métrica combina Precision e Recall, permitindo avaliar o equilíbrio entre a identificação correta de clientes que cancelaram e a quantidade de falsos positivos.

A métrica complementar utilizada foi a ROC-AUC, que avalia a capacidade do modelo de distinguir as classes.

### Resultados no conjunto de teste

| Modelo | F1-score | ROC-AUC |
|---|---:|---:|
| Regressão Logística | **0,6175** | 0,8326 |
| LightGBM | 0,6172 | **0,8374** |
| Árvore de Decisão | 0,6053 | 0,8178 |
| Random Forest | 0,5438 | 0,8080 |

### Modelo de referência (Baseline)

Também foi desenvolvido um modelo baseline utilizando `DummyClassifier`, com estratégia `most_frequent`.

O resultado obtido foi:

- F1-score: 0,0000.

Esse resultado demonstra que simplesmente prever a classe majoritária não é suficiente para identificar os clientes que cancelaram.

## Modelo Selecionado

A **Regressão Logística** foi selecionada como modelo final, pois apresentou o melhor F1-score entre os algoritmos avaliados, atingindo 0,6175 no conjunto de teste.

O modelo apresentou os seguintes resultados para a classe de cancelamento:

- Precision: 0,52.
- Recall: 0,77.
- F1-score: aproximadamente 0,62.

Na matriz de confusão, o modelo identificou corretamente 289 dos 376 clientes que cancelaram, enquanto classificou incorretamente 271 clientes ativos como possíveis cancelamentos.

Embora o LightGBM tenha apresentado o melhor ROC-AUC (0,8374), a Regressão Logística foi escolhida por apresentar o melhor resultado na métrica principal estabelecida para o projeto.

O F1-score obtido também superou a meta mínima de 0,60.

## Tecnologias e Bibliotecas

As principais ferramentas e bibliotecas utilizadas foram:

- **Python:** linguagem de programação.
- **Pandas:** manipulação e análise de dados.
- **NumPy:** operações numéricas.
- **Matplotlib:** visualização de dados.
- **Seaborn:** análise e visualização exploratória.
- **Scikit-learn:** preparação dos dados, divisão dos conjuntos, treinamento e avaliação dos modelos.
- **LightGBM:** desenvolvimento do modelo de Gradient Boosting.
- **Jupyter Notebook:** desenvolvimento e documentação das análises.
