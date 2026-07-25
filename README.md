# Manutenção Preditiva de Equipamentos Industriais

Pipeline de ciência de dados para estimar o risco de falha em equipamentos industriais a partir de dados operacionais e de sensores, priorizando a redução de falsos negativos e a interpretação dos fatores associados às falhas.

## Destaques

- Pipeline completo com 10.000 registros operacionais, da coleta à modelagem.
- Quatro estratégias de classificação comparadas com validação cruzada estratificada: baseline, Regressão Logística, Árvore de Decisão e Random Forest.
- Modelo final (Random Forest) identifica 55 das 68 falhas do conjunto de teste, com F1-score de 0,846 e ROC-AUC de 0,964.
- Análise explícita de falsos negativos e do custo operacional de alarmes falsos, não só da métrica isolada.
- Exploração complementar com aprendizado não supervisionado (K-Means, Isolation Forest), sem uso da variável-alvo.
- Projeto reproduzível: notebooks executam de ponta a ponta via `Restart Kernel and Run All`.

## Problema

Falhas inesperadas em equipamentos industriais geram custo operacional, atrasos e risco. Este projeto investiga se dados de sensores (temperatura, torque, rotação, desgaste da ferramenta) permitem identificar, com antecedência, equipamentos com maior risco de falha — apoiando a priorização de inspeções de manutenção.

## Dataset

[AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C) (UCI Machine Learning Repository, id 601), carregado programaticamente via [`ucimlrepo`](https://pypi.org/project/ucimlrepo/). 10.000 registros, 6 variáveis preditoras e a variável-alvo `Machine failure`. É um dataset sintético — essa limitação é discutida na seção [Limitações](#limitações).

## O que foi feito

- **Coletei** o dataset de forma programática e **inspecionei** tipos, valores ausentes e duplicatas.
- **Limpei e organizei** os dados, removendo colunas com vazamento de informação (indicadores de modo de falha conhecidos apenas após o evento).
- **Analisei** a distribuição das variáveis, o desbalanceamento de classes (3,4% de falhas) e as correlações com a ocorrência de falha.
- **Criei atributos derivados** (diferença de temperatura, potência estimada, faixa de desgaste da ferramenta) com base em mecanismos de falha identificados na análise exploratória.
- **Treinei e comparei** quatro modelos de classificação com validação cruzada estratificada.
- **Validei** o modelo final no conjunto de teste, com matriz de confusão, curvas ROC/Precision-Recall e análise dos erros.
- **Documentei** todo o processo em notebooks reproduzíveis, README e relatórios técnicos.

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
- [x] Notebook 04 — exploração não supervisionada (K-Means, Isolation Forest), complementar à modelagem principal
- [ ] Armazenamento do dataset bruto em Google Cloud Storage — planejado, não implementado
- [ ] Geração de relatório executivo com IA generativa (prompt estruturado, sem fine-tuning) — planejado, não implementado

## Resultados

### Comparação de modelos (conjunto de teste)

Modelo final: **Random Forest**, escolhido por equilibrar recall da classe de falha e custo de falsos positivos (melhor F1-score, ROC-AUC e PR-AUC entre os modelos treinados).

| Modelo | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| Dummy Classifier | 0,000 | 0,000 | 0,000 | — | — |
| Regressão Logística | 0,204 | 0,912 | 0,333 | 0,934 | 0,446 |
| Árvore de Decisão | 0,450 | 0,853 | 0,589 | 0,886 | 0,804 |
| **Random Forest** | **0,887** | **0,809** | **0,846** | **0,964** | **0,849** |

A Regressão Logística maximiza o recall isoladamente (91,2%), mas gera 242 falsos positivos no teste — 12,5% de todos os equipamentos sem falha sinalizados incorretamente. O Random Forest recupera 80,9% das falhas com apenas 7 falsos positivos, o que motivou a escolha (detalhamento do trade-off em `reports/relatorio_final.pdf`).

### Matriz de confusão — Random Forest (conjunto de teste, 2.000 registros)

| | Previsto: sem falha | Previsto: falha |
|---|---:|---:|
| **Real: sem falha** (1.932) | 1.925 | 7 |
| **Real: falha** (68) | 13 | 55 |

### Variáveis mais relevantes (Random Forest, importância por redução de impureza)

| Variável | Importância |
|---|---:|
| Torque (Nm) | 0,205 |
| Velocidade de rotação (rpm) | 0,204 |
| Potência estimada (W) | 0,198 |
| Desgaste da ferramenta (min) | 0,132 |
| Diferença de temperatura processo-ar (K) | 0,087 |

Torque, velocidade de rotação e potência dominam a importância do modelo, consistentes com os mecanismos de falha por potência (`PWF`) e dissipação de calor (`HDF`) identificados na análise exploratória (`notebooks/02_limpeza_e_analise_exploratoria.ipynb`, `reports/primeiras_impressoes.pdf`).

### Exploração complementar não supervisionada (Notebook 04)

Sem utilizar a variável-alvo no treinamento, K-Means e Isolation Forest também capturam sinal de risco nas variáveis operacionais, embora mais fraco do que o modelo supervisionado:

| Método | Achado | Comparação |
|---|---|---|
| K-Means (k=3) | Cluster de maior risco: 5,49% de taxa de falha (3.753 registros) | 1,6× a taxa geral do dataset (3,39%) |
| Isolation Forest | 93 de 339 falhas reais capturadas como anomalia (27,4%) | Taxa de falha entre anômalos 10,8× maior que entre normais (27,4% vs. 2,55%) |

Essa etapa é exploratória e não substitui a modelagem principal — o modelo final do projeto continua sendo o Random Forest supervisionado. Detalhes em `notebooks/04_exploracao_nao_supervisionada.ipynb`.

## Relatórios

- [`reports/primeiras_impressoes.pdf`](reports/primeiras_impressoes.pdf) — entendimento dos dados e análise exploratória (Notebooks 01 e 02).
- [`reports/relatorio_final.pdf`](reports/relatorio_final.pdf) — modelagem, avaliação de modelos e conclusões (Notebook 03).

## Limitações

- O dataset é sintético (AI4I 2020) e pode não representar todas as condições de uma indústria real.
- Correlação não implica causalidade, e o modelo não substitui avaliação técnica especializada.
- **O desempenho no conjunto de teste não garante o mesmo desempenho em produção** — validar com dados reais e acompanhamento de especialistas do domínio é necessário antes de qualquer uso operacional.
- A escolha do modelo final assume que o custo de uma falha não detectada é comparável ao custo de poucas inspeções desnecessárias; sem uma matriz de custos real da área de manutenção, essa é uma aproximação, não uma verdade de negócio validada.

## Autor

**Bruno Ribeiro da Silveira** — Graduando em Ciência da Computação, Instituto Federal de Goiás — Câmpus Anápolis.
