# IA26_P02_G02 · Projeto 02 de Inteligência Artificial (2026-27)

Repositório do 2.º Trabalho Prático da unidade curricular de Inteligência Artificial: criação de modelos de *Machine Learning* para analisar um dataset.

**Tema:** risco de crédito e inclusão financeira (Home Credit Default Risk).

**Pergunta:** conseguimos avaliar bem o risco de clientes sem historial de crédito, ou os modelos só funcionam para quem já tem historial? E o historial interno na Home Credit compensa essa falta?

## Notebooks
| Notebook | Conteúdo |
|---|---|
| `01_eda.ipynb` | Análise exploratória, qualidade dos dados, grupos com/sem historial (externo e interno) |
| `02_classify.ipynb` | Árvore de decisão implementada de raiz |
| `03_clusters.ipynb` | K-Means implementado de raiz |
| `04_assoc_rules.ipynb` | Apriori |

## Dados (colocar em `data/`)
Fonte: https://www.kaggle.com/competitions/home-credit-default-risk/data

1. Iniciar sessão no Kaggle.
2. Abrir a competição e aceitar as regras ("Join Competition" / "I Understand and Accept").
3. Descarregar estes ficheiros (não é preciso o ZIP completo de 2,68 GB):
   - `application_train.csv` (tabela principal, com `TARGET`)
   - `bureau.csv` (créditos noutras instituições: define quem tem historial externo)
   - `installments_payments.csv`, `POS_CASH_balance.csv`, `credit_card_balance.csv` (historial interno na Home Credit)
   - `previous_application.csv` (pedidos anteriores na Home Credit, incluindo recusados)
   - `HomeCredit_columns_description.csv` (dicionário de dados)
4. Guardar todos na pasta `data/` e correr primeiro o `01_eda.ipynb`, que gera o `data/application_eda.pkl` usado pelos notebooks seguintes.

Os dados não vão para o GitHub (estão no `.gitignore`): as regras da competição não permitem redistribuí-los.

## Resultados
A pasta `resultados/` tem os números-chave da EDA (`eda_resultados.json`), as figuras e o dicionário das variáveis criadas pelo grupo.

## Instalação
```
pip install -r requirements.txt
```
