# IA26_P02_G02 · Projeto 02 de Inteligência Artificial (2026-27)

**Tema:** risco de crédito e inclusão financeira (Home Credit Default Risk).

**Pergunta:** conseguimos avaliar bem o risco de clientes sem historial de crédito, ou os modelos só funcionam para quem já tem historial?

## Notebooks
| Notebook | Conteúdo |
|---|---|
| `01_eda.ipynb` | Análise exploratória, qualidade dos dados, grupos com/sem historial |
| `02_classify.ipynb` | Árvore de decisão implementada de raiz |
| `03_clusters.ipynb` | K-Means implementado de raiz |
| `04_assoc_rules.ipynb` | Apriori |

## Dados (colocar em `data/`)
Fonte: https://www.kaggle.com/competitions/home-credit-default-risk/data

1. Iniciar sessão no Kaggle.
2. Abrir a competição e aceitar as regras ("Join Competition" / "I Understand and Accept").
3. Descarregar estes 3 ficheiros (não é preciso o ZIP completo de 2,68 GB):
   - `application_train.csv` (tabela principal, com `TARGET`)
   - `bureau.csv` (créditos anteriores noutras instituições: define quem tem historial)
   - `HomeCredit_columns_description.csv` (dicionário de dados)
4. Guardar os três na pasta `data/`.

Os CSV não vão para o GitHub (estão no `.gitignore`): as regras da competição não permitem redistribuir os dados.

## Instalação
```
pip install -r requirements.txt
```
