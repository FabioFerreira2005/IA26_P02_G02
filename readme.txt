IA26_P02_G02 · Projeto 02 de Inteligência Artificial (2026-27)
Licenciatura em Engenharia de Sistemas Informáticos · IPCA · Grupo G02

Repositório GitHub (privado):
https://github.com/FabioFerreira2005/IA26_P02_G02

Grupo:
- André Rodrigues   · n.º 26900
- Tiago Gonçalves   · n.º 29389
- Fábio Ferreira    · n.º 29365
- Alexandre Silva   · n.º 29382

Tema: risco de crédito e inclusão financeira (Home Credit Default Risk).
Pergunta: conseguimos avaliar bem o risco de clientes sem historial de crédito
externo? E o historial interno na Home Credit compensa essa falta?

NOTEBOOKS (correr por esta ordem)
1. 01_eda.ipynb          Análise exploratória; gera data/application_eda.pkl
2. 02_classify.ipynb     Árvore de decisão de raiz (CART e ID3), otimização,
                         comparação de modelos e modelo final (~30 min)
3. 03_clusters.ipynb     K-Means de raiz, escolha de K e análise dos clusters (~6 min)
4. 04_assoc_rules.ipynb  Apriori de raiz e regras de associação (~1 min)
Os notebooks 02, 03 e 04 dependem apenas do 01_eda.

DADOS (não incluídos: as regras da competição Kaggle não permitem redistribuí-los)
Fonte: https://www.kaggle.com/competitions/home-credit-default-risk/data
1. Iniciar sessão no Kaggle e aceitar as regras da competição.
2. Descarregar: application_train.csv, bureau.csv, installments_payments.csv,
   POS_CASH_balance.csv, credit_card_balance.csv, previous_application.csv e
   HomeCredit_columns_description.csv.
3. Colocar os ficheiros na pasta data/ do projeto.

INSTALAÇÃO
python -m pip install -r requirements.txt
(Python 3.13 ou superior; pandas 3.x)

OUTROS FICHEIROS
- resultados/  tabelas e figuras exportadas por cada notebook
- docs/        enunciado, guias de estudo e versões anteriores dos notebooks
- README.md    descrição detalhada do projeto
