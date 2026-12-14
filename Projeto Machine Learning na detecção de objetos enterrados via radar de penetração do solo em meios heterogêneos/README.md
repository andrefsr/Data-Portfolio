# Machine Learning for Buried Object Detection Using Ground Penetrating Radar in Heterogeneous Soils

## 1. Sobre o projeto

Este projeto investiga a aplicação de técnicas de **Machine Learning na detecção e localização de objetos enterrados utilizando Ground Penetrating Radar (GPR)** em meios com diferentes características e níveis de heterogeneidade.

O trabalho foi desenvolvido no contexto de pesquisa de mestrado e busca combinar simulações eletromagnéticas, processamento de sinais, análise estatística e aprendizado de máquina para investigar a influência das propriedades do solo no desempenho dos modelos preditivos.

A partir de simulações numéricas de propagação eletromagnética, foram gerados radargramas (*B-scans*) correspondentes a diferentes cenários de solo e configurações geométricas do objeto enterrado. Esses dados foram posteriormente processados para extração de atributos (*feature extraction*), análise exploratória e treinamento de modelos de Machine Learning.

O objetivo é investigar a capacidade dos algoritmos de identificar a presença de objetos enterrados e estimar suas características geométricas a partir dos sinais registrados pelo sistema GPR.

## 2. Modelo físico e configuração do problema

O problema estudado consiste na detecção de um objeto condutor enterrado em um meio constituído por solo heterogêneo.

O objeto é representado como um cilindro condutor elétrico perfeito (*Perfect Electric Conductor - PEC*), enquanto o solo apresenta variações espaciais em suas propriedades eletromagnéticas.

A configuração geométrica considera os parâmetros de posição horizontal, profundidade e raio do objeto, permitindo investigar a influência desses parâmetros nas respostas eletromagnéticas obtidas.

![Configuração geométrica do problema de detecção de objetos enterrados](figures/2cenario.png)

## 3. Metodologia

O desenvolvimento do projeto foi dividido em cinco etapas principais:

![Fluxograma da metodologia utilizada no projeto](figures/2pipeline.png)

### 3.1. Geração dos meios heterogêneos

Foram construídos modelos numéricos de solos com diferentes características eletromagnéticas, considerando variações espaciais de suas propriedades.

A heterogeneidade do meio constitui um aspecto importante do problema, uma vez que as variações nas propriedades do solo podem produzir espalhamentos e reflexões adicionais, interferindo na resposta eletromagnética associada ao objeto enterrado.

### 3.2. Simulações eletromagnéticas e geração dos B-scans

A partir dos modelos de solo e das configurações geométricas dos objetos, foram realizadas simulações numéricas para obtenção dos sinais eletromagnéticos.

Os resultados são representados por radargramas (*B-scans*), que contêm a distribuição espaço-temporal do campo elétrico registrado durante a aquisição simulada.

A figura abaixo apresenta um exemplo de meio heterogêneo e o respectivo radargrama obtido para uma das configurações simuladas.

![Exemplo de solo heterogêneo e respectivo B-scan](figures/2ex_solo_3.png)

### 3.3. Extração de atributos (Feature Extraction)

Após a geração dos radargramas, foram desenvolvidas rotinas de processamento para extrair atributos capazes de caracterizar os sinais e fornecer informações relevantes aos modelos de aprendizado de máquina.

Essa etapa busca transformar as matrizes dos B-scans em representações quantitativas, possibilitando a aplicação de algoritmos de classificação e regressão.

Os atributos extraídos são utilizados como variáveis de entrada dos modelos preditivos.

### 3.4. Análise exploratória dos dados

Foi realizada uma análise exploratória para investigar o comportamento dos atributos e identificar diferenças entre os cenários simulados.

Entre as análises desenvolvidas, destaca-se a comparação da distribuição de energia dos sinais para os diferentes tipos de solo.

![Distribuição da energia dos sinais para os diferentes tipos de solo](figures/2eda_energy_soil.png)

Essa análise permite investigar como as características do meio influenciam os sinais registrados e avaliar a existência de padrões que possam contribuir para a tarefa de detecção.

### 3.5. Machine Learning

Na etapa final, os atributos extraídos dos radargramas são utilizados para treinamento e avaliação de modelos de aprendizado de máquina.

O problema envolve principalmente duas tarefas:

- **Classificação:** identificação da presença ou ausência de um objeto enterrado.
- **Regressão:** estimativa dos parâmetros associados à localização e às características geométricas do objeto.

O desempenho dos modelos é investigado por meio de métricas quantitativas e comparações entre os valores reais e estimados.

## 4. Resultados

### 4.1. Classificação da presença de objetos

A matriz de confusão permite avaliar o desempenho do modelo na identificação da presença ou ausência do objeto enterrado.

![Matriz de confusão do modelo de classificação](figures/2cm_presenca_2.png)

A matriz apresentada contém os seguintes resultados:

- Verdadeiros negativos: 1041.
- Falsos positivos: 177.
- Falsos negativos: 151.
- Verdadeiros positivos: 3631.

Considerando a classe 1 como presença do objeto, os resultados permitem avaliar a capacidade do modelo de identificar corretamente os cenários com alvos enterrados, bem como os erros de classificação.

### 4.2. Estimativa da posição do objeto

Além da identificação da presença do objeto, o projeto investiga a capacidade dos modelos de estimar sua localização espacial.

A figura apresenta uma comparação visual entre as posições reais e estimadas para diferentes configurações do problema.

![Comparação entre as posições reais e estimadas dos objetos](figures/2visual_comparison.png)

Essa análise permite visualizar os desvios entre as estimativas e as posições efetivamente utilizadas nas simulações.

## 5. Ferramentas e tecnologias

As principais ferramentas e bibliotecas utilizadas no desenvolvimento do projeto incluem:

- **Python:** linguagem utilizada para processamento dos dados, extração de atributos e implementação dos modelos.
- **gprMax:** ferramenta de simulação eletromagnética.
- **NumPy:** operações numéricas e manipulação de matrizes.
- **Pandas:** organização e processamento dos conjuntos de dados.
- **h5py:** leitura e manipulação dos arquivos de simulação HDF5.
- **SciPy:** processamento e análise dos sinais.
- **Matplotlib:** visualização dos dados e apresentação dos resultados.
- **Scikit-learn:** implementação e avaliação de modelos de Machine Learning.
- **XGBoost:** desenvolvimento de modelos baseados em gradient boosting, quando aplicável aos experimentos.
- **PyTorch** aplicação do algoritmo MLP e CNN na predição.

## 6. Organização do repositório

O repositório está organizado da seguinte maneira:

```text
Projeto_Machine_Learning_GPR/
│
├── Data/
│   └── Bases de dados e resultados das simulações
│
├── Notebooks/
│   └── Códigos e experimentos em Jupyter Notebook
│
├── figures/
│   └── Imagens e gráficos utilizados no README
│
├── Artigo.pdf
│
└── README.md
```

### Descrição dos diretórios

- **Data:** contém os dados utilizados nas análises, incluindo resultados das simulações e conjuntos de atributos.
- **Notebooks:** reúne os códigos desenvolvidos para geração e processamento dos dados, análise exploratória, extração de atributos e treinamento dos modelos.
- **figures:** armazena as figuras utilizadas na documentação do projeto.
- **Artigo.pdf:** documento técnico com a descrição detalhada do problema, metodologia e resultados da pesquisa.

## 7. Considerações finais

O projeto busca explorar a integração entre simulações eletromagnéticas e técnicas de aprendizado de máquina para solucionar problemas de detecção e localização de objetos enterrados.

Além da construção dos modelos preditivos, a investigação considera a influência das características do solo sobre os sinais GPR, buscando compreender como a heterogeneidade do meio interfere na extração de informações e no desempenho dos algoritmos.

A abordagem permite explorar a utilização de métodos estatísticos e computacionais em problemas de engenharia, destacando o potencial do Machine Learning na interpretação de sinais eletromagnéticos e na identificação de objetos em ambientes complexos.

## 8. Documento técnico

Para uma descrição mais detalhada da fundamentação teórica, modelagem eletromagnética, metodologia computacional e resultados obtidos, consulte o artigo disponível no repositório:

[**Artigo completo — Projeto de Machine Learning e GPR (PDF)**](Artigo.pdf)

---

**Área de estudo:** Machine Learning | Ground Penetrating Radar | Computational Electromagnetics | Signal Processing | Statistical Learning