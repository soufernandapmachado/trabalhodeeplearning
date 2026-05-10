# Atividade: Underfitting, Overfitting e Regularização (Fashion MNIST)

Este projeto contém um notebook para estudar comportamento de modelos de redes neurais em três cenários:

- Underfitting
- Overfitting
- Regularização com Dropout e EarlyStopping

## Arquivos

- atividade_overfitting.ipynb: notebook principal da atividade
- requirements: dependências necessárias

## Requisitos

- Python 3.10+ (recomendado)
- Pip

Dependências usadas:

- tensorflow
- matplotlib
- numpy

## Como executar

1. Abra a pasta encontro12 no VS Code.
2. Ative seu ambiente virtual.
3. Instale as dependências:
   pip install -r requirements
4. Abra o notebook atividade_overfitting.ipynb.
5. Selecione o kernel Python do ambiente atual.
6. Execute as células em ordem.

## O que observar no notebook

- Underfitting: modelo pequeno com menor capacidade de aprendizado.
- Overfitting: modelo grande que tende a melhorar treino e piorar generalização.
- Regularização: uso de Dropout e EarlyStopping para reduzir overfitting.

## Perguntas finais esperadas

Ao final do notebook, responda:

- Qual modelo apresentou underfitting?
- Qual modelo apresentou overfitting?
- O Dropout ajudou? Como?
- O EarlyStopping interrompeu o treinamento em qual momento?
- Qual modelo apresentou melhor generalização?
