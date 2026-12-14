# An Introduction to Statistical Learning — Python Implementations

## Sobre o projeto

Este repositório reúne implementações computacionais, experimentos e estudos desenvolvidos durante a leitura do livro **An Introduction to Statistical Learning**, uma importante referência introdutória nas áreas de Estatística, Aprendizado Estatístico e Machine Learning.

O objetivo principal deste trabalho é consolidar os fundamentos teóricos apresentados no livro por meio de implementações em Python, explorando diferentes técnicas estatísticas e algoritmos de aprendizado de máquina, bem como suas aplicações em conjuntos de dados reais.

Cada diretório corresponde a um capítulo ou tópico estudado e contém as bases de dados utilizadas, os códigos desenvolvidos em Jupyter Notebook e um relatório em PDF com a descrição das metodologias aplicadas, os resultados obtidos e as principais conclusões.

## Organização do repositório

O repositório está dividido em 11 diretórios, organizados de acordo com os tópicos estudados:

| Diretório | Conteúdo |
|---|---|
| 1 - Aprendizado Estatístico | Fundamentos do aprendizado estatístico e conceitos introdutórios de Machine Learning. |
| 2 - Regressão Linear | Modelos de regressão linear simples e múltipla, estimação e avaliação de modelos. |
| 3 - Classificação (RegLog, LDA e QDA) | Regressão logística, Linear Discriminant Analysis (LDA) e Quadratic Discriminant Analysis (QDA). |
| 4 - Reamostragem | Métodos de validação e reamostragem, incluindo Cross-Validation e Bootstrap. |
| 5 - Seleção de Atributos | Técnicas de seleção de variáveis e comparação de modelos. |
| 6 - Regularização (Ridge e Lasso) | Regressão Ridge, Lasso e métodos de regularização. |
| 7 - Redução de Dimensionalidade | Técnicas de redução de dimensionalidade e extração de características. |
| 8 - Métodos Baseados em Árvores | Árvores de decisão, Bagging, Random Forest e Boosting. |
| 9 - Support Vector Machines | Máquinas de vetores de suporte e métodos de classificação associados. |
| 10 - Deep Learning | Fundamentos de redes neurais artificiais e modelos de Deep Learning. |
| 11 - Aprendizado Não Supervisionado | Métodos de clustering e análise de agrupamentos. |

## Visualização dos Resultados

A seguir, são apresentados alguns resultados obtidos durante as implementações dos métodos estudados.

### Regressão Linear

![Resultados de Regressão Linear](figures/regression_comparison.png)

### Métodos de Classificação

![Resultados de Classificação 1](figures/confusion_matrix.png)

![Resultados de Classificação 2](figures/ROC_curve.png)

### Deep Learning

![Resultados de Deep Learning 1](figures/deep_learning.png)

![Resultados de Deep Learning 2](figures/cm_mnist.png)

### Aprendizado Não Supervisionado

![Resultados de Clustering](figures/clustering_results.png)

Para uma análise detalhada das metodologias, experimentos e resultados, consulte os relatórios em PDF disponíveis nos respectivos diretórios.

## Organização dos diretórios

Cada diretório contém os materiais referentes ao respectivo tópico:

- **Bases de dados:** conjuntos de dados utilizados nos experimentos e implementações.
- **Jupyter Notebooks:** códigos desenvolvidos em Python, incluindo exploração dos dados, implementação dos métodos, treinamento dos modelos e avaliação dos resultados.
- **Relatórios em PDF:** documentação dos experimentos, apresentando os fundamentos dos métodos utilizados, as metodologias adotadas, os resultados obtidos e as respectivas análises.

## Tecnologias e ferramentas

As principais ferramentas utilizadas no desenvolvimento deste projeto são:

- **Python:** linguagem utilizada para as implementações computacionais.
- **Jupyter Notebook:** ambiente interativo para desenvolvimento dos códigos, experimentos e análises.
- **NumPy e Pandas:** manipulação e processamento de dados.
- **Matplotlib:** visualização gráfica dos resultados.
- **Scikit-learn:** implementação e avaliação dos algoritmos de aprendizado de máquina.
- **PyTorch:** implementação de técnicas e algoritmos de Deep Learning.

## Objetivos de aprendizagem

O desenvolvimento deste repositório busca consolidar conhecimentos nas seguintes áreas:

- Fundamentos matemáticos e estatísticos do aprendizado de máquina.
- Modelagem estatística e análise de regressão.
- Métodos de classificação e aprendizado supervisionado.
- Validação de modelos e métodos de reamostragem.
- Seleção de atributos e regularização.
- Redução de dimensionalidade.
- Métodos ensemble e aprendizado baseado em árvores.
- Máquinas de vetores de suporte.
- Redes neurais artificiais e Deep Learning.
- Aprendizado não supervisionado e técnicas de clustering.

Além da implementação dos algoritmos, busca-se compreender suas hipóteses, propriedades, limitações e comportamento em diferentes conjuntos de dados.

## Referência bibliográfica

JAMES, Gareth; WITTEN, Daniela; HASTIE, Trevor; TIBSHIRANI, Robert; TAYLOR, Jonathan. *An Introduction to Statistical Learning: With Applications in Python*. Springer.

**Observação:** Este repositório consiste em implementações e estudos independentes desenvolvidos durante a leitura da obra. Os códigos, experimentos e relatórios têm finalidade educacional e de estudo, não constituindo soluções oficiais dos exercícios ou materiais dos autores.