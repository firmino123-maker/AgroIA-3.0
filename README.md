# AgroIA 3.0

## Sistema de recomendação de culturas agrícolas baseado em Machine Learning

Projeto acadêmico desenvolvido na Universidade São Judas Tadeu, em 2026.

## Objetivo

Desenvolver um sistema de recomendação de culturas agrícolas utilizando algoritmos de aprendizado de máquina e indicadores ambientais e nutricionais.

## Integrantes

- Arthur Rodrigues Bruschi
- Augusto Dalmazzo Silva
- David Lanne Garcia de Oliveira
- Matheus Firmino Gonçalves

## Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Ipywidgets

## Evolução do projeto

### Versão 1.0

Coleta, análise exploratória e desenvolvimento inicial utilizando uma base de 8.000 registros e 11 culturas agrícolas.

### Versão 2.0

Comparação de sete algoritmos de classificação, diferentes configurações de indicadores e investigação de novas bases de dados.

Também foi analisada a possibilidade de utilização do Zoneamento Agrícola de Risco Climático (ZARC), com mais de 4,5 milhões de registros.

O ZARC não foi utilizado no treinamento devido à incompatibilidade direta de sua estrutura com os indicadores necessários ao sistema.

### Versão 3.0

Implementação definitiva utilizando uma nova base de 2.200 registros, 22 culturas agrícolas e sete indicadores.

## Modelos definitivos

| Modelo | Indicadores | Acurácia de teste |
|---|---:|---:|
| Random Forest | 4 | 95,91% |
| Gaussian Naive Bayes | 7 | 99,55% |

## Metodologia

- Aprendizado supervisionado.
- Classificação multiclasse.
- Divisão estratificada de 80% para treinamento e 20% para teste.
- Validação cruzada de cinco folds.
- Padronização dos indicadores.
- Comparação com DummyClassifier.
- Avaliação de overfitting e underfitting.
- Matrizes de confusão.
- Acurácia, precisão, recall e F1-Score.

## Como executar

1. Acesse o notebook pelo Google Colab.
2. Faça o upload do arquivo data_core.csv quando solicitado.
3. Execute as células na ordem apresentada.
4. Aguarde o treinamento dos modelos.
5. Selecione o modo simples ou avançado.
6. Preencha os indicadores solicitados.
7. Obtenha a recomendação agrícola.

[Abrir projeto no Google Colab](https://colab.research.google.com/drive/1FvQoVqQrq40xX25x61ubbBgY5blXqV9P?usp=sharing)

## Fontes de dados

- [Crop and Soil Dataset](https://www.kaggle.com/datasets/shankarpriya2913/crop-and-soil-dataset)
- [Crop Recommendation System](https://github.com/KRUTHIKTR/Crop-Recommendation-System-Using-Machine-Learning)
- [ZARC - Ministério da Agricultura](https://dados.agricultura.gov.br/dataset/tabua-de-risco-zoneamento-agricola-de-risco-climatico)

## Limitações

O sistema possui caráter acadêmico e experimental. As recomendações são limitadas às culturas presentes na base de treinamento e não substituem a avaliação de um profissional de agronomia.

## Instituição

Universidade São Judas Tadeu

Engenharia da Computação — 2026
