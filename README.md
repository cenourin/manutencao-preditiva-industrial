# Manutenção Preditiva de Equipamentos Industriais

Pipeline de ciência de dados para estimar o risco de falha em equipamentos industriais a partir de dados operacionais e de sensores, priorizando a redução de falsos negativos e a interpretação dos fatores associados às falhas.

## Problema

Falhas inesperadas em equipamentos industriais geram custo operacional, atrasos e risco. Este projeto investiga se dados de sensores (temperatura, torque, rotação, desgaste da ferramenta) permitem identificar, com antecedência, equipamentos com maior risco de falha — apoiando a priorização de inspeções de manutenção.

## Dataset

[AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C) (UCI Machine Learning Repository, id 601), carregado programaticamente via [`ucimlrepo`](https://pypi.org/project/ucimlrepo/). 10.000 registros, 6 variáveis preditoras e a variável-alvo `Machine failure`.

## Tecnologias

Python · pandas · NumPy · Matplotlib · scikit-learn · Jupyter Notebook · joblib

## Estrutura

```text
.
├── data/
│   ├── raw/            # dataset bruto (não versionado)
│   └── processed/      # dados tratados (não versionado)
├── notebooks/
│   ├── 01_entendimento_dos_dados.ipynb
│   ├── 02_limpeza_e_analise_exploratoria.ipynb
│   ├── 03_modelagem_e_avaliacao.ipynb
│   └── 04_exploracao_nao_supervisionada.ipynb
├── src/
├── models/
├── reports/
│   └── figures/
├── requirements.txt
└── README.md
```

## Como executar

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Execute os notebooks em ordem, a partir de `01_entendimento_dos_dados.ipynb`. Cada notebook roda de forma independente via `Restart Kernel and Run All` — o dataset bruto é baixado automaticamente na primeira execução e salvo em `data/raw/`.

## Status atual

- [x] Notebook 01 — entendimento dos dados
- [x] Notebook 02 — limpeza e análise exploratória
- [x] Notebook 03 — modelagem e avaliação (baseline, Regressão Logística, Árvore de Decisão, Random Forest, validação cruzada, matriz de confusão, análise de falsos negativos)
- [x] Notebook 04 — exploração não supervisionada (K-Means, Isolation Forest)
- [ ] Armazenamento do dataset bruto em Google Cloud Storage
- [ ] Geração de relatório executivo com IA generativa (prompt estruturado, sem fine-tuning)

## Resultados (conjunto de teste)

Modelo final: **Random Forest**, escolhido por equilibrar recall da classe de falha e custo de falsos positivos (melhor F1-score, ROC-AUC e PR-AUC entre os modelos treinados).

| Modelo | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| Dummy Classifier | 0,000 | 0,000 | 0,000 | — | — |
| Regressão Logística | 0,204 | 0,912 | 0,333 | 0,934 | 0,446 |
| Árvore de Decisão | 0,450 | 0,853 | 0,589 | 0,886 | 0,804 |
| **Random Forest** | **0,887** | **0,809** | **0,846** | **0,964** | **0,849** |

O Random Forest detecta 55 das 68 falhas do teste (13 falsos negativos) com apenas 7 falsos positivos em 1.932 registros sem falha. As variáveis mais relevantes são `Torque`, `Rotational speed` e `power`, consistentes com os mecanismos de falha por potência (`PWF`) e dissipação de calor (`HDF`) identificados na análise exploratória. Detalhes completos em `notebooks/03_modelagem_e_avaliacao.ipynb` e `reports/insights.md`.

Como exploração complementar (Notebook 04), K-Means e Isolation Forest confirmam sinal de risco nas variáveis operacionais sem usar a variável-alvo (cluster de maior risco com taxa de falha 62% acima da média; anomalias com taxa de falha 10,8x maior que registros normais), mas com desempenho bem abaixo do modelo supervisionado — como esperado, já que não usam os rótulos.

## Relatórios

- [`reports/primeiras_impressoes.pdf`](reports/primeiras_impressoes.pdf) — entendimento dos dados e análise exploratória (Notebooks 01 e 02).
- [`reports/relatorio_final.pdf`](reports/relatorio_final.pdf) — modelagem, avaliação de modelos e conclusões (Notebook 03).

## Limitações

O dataset é sintético e pode não representar todas as condições de uma indústria real; correlação não implica causalidade; o modelo não substitui avaliação técnica especializada.

## Autor

**Bruno Ribeiro da Silveira** — Graduando em Ciência da Computação, Instituto Federal de Goiás — Câmpus Anápolis.
