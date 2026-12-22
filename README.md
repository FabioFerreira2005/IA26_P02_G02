# IA26_P02_G02 · Projeto 02 de Inteligência Artificial (2026-27)

Repositório do 2.º Trabalho Prático da unidade curricular de Inteligência Artificial: criação de modelos de *Machine Learning* para analisar um dataset.

**Tema:** risco de crédito e inclusão financeira (Home Credit Default Risk).

**Pergunta:** conseguimos avaliar bem o risco de clientes sem historial de crédito, ou os modelos só funcionam para quem já tem historial? E o historial interno na Home Credit compensa essa falta?

## Notebooks

| Notebook | Conteúdo |
|---|---|
| `01_eda.ipynb` | Análise exploratória, qualidade dos dados, grupos com/sem historial (externo e interno) e variáveis de comportamento recente no historial interno (secção 8.5) |
| `02_classify.ipynb` | Árvore de decisão implementada de raiz, otimização dos hiperparâmetros, comparação com outros modelos, *bagging* das nossas árvores implementado de raiz, modelo final (*gradient boosting* otimizado), regra de decisão com recall mínimo, análise dos falsos alertas e desempenho por grupo com/sem historial externo |
| `03_clusters.ipynb` | K-Means implementado de raiz |
| `04_assoc_rules.ipynb` | Apriori implementado de raiz, descoberta de regras de associação e comparação de perfis de incumprimento com/sem historial externo |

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

A pasta `resultados/` contém os resultados exportados pelos notebooks,
organizados em subpastas independentes:

- `resultados/01_eda/` — números-chave da EDA, figuras, dicionário
  de colunas e variáveis criadas pelo grupo.
- `resultados/02_classify/` — validação da árvore, grelha de
  hiperparâmetros, comparação de modelos, resultados por grupo e por
  conjunto de variáveis, importância das variáveis e figuras.
- `resultados/04_assoc_rules/` — regras de associação, análise de
  sensibilidade dos parâmetros, frequência dos itens, comparação
  de perfis, análise de consistência, figuras e síntese dos resultados.

Cada notebook é responsável por gerar e exportar os seus próprios resultados.

## Instalação

Recomenda-se a utilização de um ambiente virtual Python.

Criar o ambiente virtual:

```bash
python -m venv .venv
```

Ativar o ambiente virtual (Windows):

```powershell
.\.venv\Scripts\Activate.ps1
```

Instalar as dependências:

```bash
python -m pip install -r requirements.txt
```

## Execução

1. Descarregar os datasets e colocá-los na pasta `data/`.
2. Executar o notebook `01_eda.ipynb` para preparar os dados.
3. Executar os restantes notebooks utilizando o ficheiro
   `data/application_eda.pkl`.

O `02_classify.ipynb` demora cerca de 25 minutos a executar (treina perto de 200 árvores na procura de hiperparâmetros, seis modelos de comparação, 120 árvores no *bagging* de raiz, o modelo final e a repetição em cinco divisões dos dados).

Os notebooks de classificação, clustering e regras de associação
são independentes entre si, dependendo apenas dos dados preparados pela EDA.