# Predição de Risco de Crédito — Give Me Some Credit

Projeto desenvolvido para a disciplina de  
**Redes Neurais e Aprendizado Profundo**  
Universidade Federal de Ouro Preto (UFOP)

Autor: Piero Arturo Cárdenas Angulo

---

## Descrição do Projeto

Este projeto aplica técnicas de aprendizado de máquina e deep learning
para prever inadimplência utilizando o dataset do desafio Kaggle
Give Me Some Credit.

O foco principal é a implementação e avaliação de uma rede neural
do tipo Multi-Layer Perceptron (MLP), comparando seu desempenho
com modelos tradicionais de machine learning.

---

## Modelos Implementados

- Logistic Regression
- Random Forest
- XGBoost
- Rede Neural MLP (PyTorch)

---

## Rede Neural

A rede neural implementada é um Multi-Layer Perceptron com:

- Batch Normalization
- Dropout
- Adam optimizer
- BCEWithLogitsLoss
- Early stopping
- Validação cruzada

Resultado médio da rede neural:

ROC-AUC ≈ 0.83

---

## Tecnologias

- Python
- PyTorch
- Scikit-learn
- XGBoost
- Pandas
- NumPy
