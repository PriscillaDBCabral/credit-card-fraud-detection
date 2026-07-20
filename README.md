# Detecção de Fraude em Transações de Cartão de Crédito

## Contexto e pergunta de negócio

Instituições financeiras processam milhões de transações por dia, e fraudes
representam uma fração muito pequena, porém extremamente custosa, desse
volume. Este projeto investiga: **quais padrões estatísticos e comportamentais
diferenciam uma transação fraudulenta de uma transação legítima, e como
esses sinais poderiam alimentar um sistema de alerta de compliance?**

A abordagem aqui segue uma lógica investigativa (perícia de dados): observar
evidências, testar hipóteses sobre anomalias, e chegar a conclusões acionáveis
— e não apenas descrever os dados.

## Dataset

- Fonte: [Credit Card Fraud Detection (ULB)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- ~285 mil transações, 492 classificadas como fraude (~0,17%)
- Features V1–V28 anonimizadas (PCA), além de `Amount`, `Time` e `Class`

## Estrutura do repositório

```
credit-card-fraud-detection/
├── README.md
├── dados/
│   └── creditcard.csv          # não versionar (adicionar ao .gitignore)
├── sql/
│   └── 01_exploracao.sql       # primeiras queries exploratórias
├── notebooks/
│   ├── 01_analise_exploratoria.ipynb
│   ├── 02_analise_estatistica.ipynb   # Z-Score, IQR, distribuição
│   └── 03_modelo_preditivo.ipynb      # classificação (fase futura)
├── imagens/
│   └── graficos gerados para o README
└── .gitignore
```

## Etapas do projeto

1. **Exploração (SQL)** — volume de transações, proporção fraude/não-fraude, estatísticas de `Amount`
2. **Análise estatística** — outliers via Z-Score e IQR, comparação de distribuições entre classes
3. **Investigação de padrões** — quais variáveis mais se destacam nas transações fraudulentas
4. **Modelo preditivo** — classificação (regressão logística / árvore de decisão)
5. **Conclusão acionável** — que tipo de alerta um sistema de compliance deveria gerar a partir desses sinais

## Ferramentas

SQL, Python (pandas, numpy, scikit-learn, matplotlib/seaborn)

## Status

🔄 Em andamento — fase de exploração
