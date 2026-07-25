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

## Dataset e artigo de referência

O projeto utiliza o **AI4I 2020 Predictive Maintenance Dataset** (UCI Machine Learning Repository, id 601), carregado programaticamente via [`ucimlrepo`](https://pypi.org/project/ucimlrepo/): 10.000 registros, 6 variáveis preditoras e a variável-alvo `Machine failure`. É um dataset sintético — essa limitação é discutida na seção [Limitações](#limitações).

O dataset foi publicado junto ao artigo que descreve sua construção e os mecanismos de falha simulados (TWF, HDF, PWF, OSF, RNF), usados neste projeto para interpretar os resultados dos modelos:

> MATZKA, S. **AI4I 2020 Predictive Maintenance Dataset**. UCI Machine Learning Repository, 2020. Disponível em: [doi.org/10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C).
>
> MATZKA, S. Explainable Artificial Intelligence for Predictive Maintenance Applications. **In:** 2020 Third International Conference on Artificial Intelligence for Industries (AI4I). p. 69-74, 2020. DOI: [10.1109/AI4I49448.2020.00023](https://doi.org/10.1109/AI4I49448.2020.00023).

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

### Desbalanceamento da variável-alvo

A variável-alvo `Machine failure` apresenta forte desbalanceamento: 9.661 registros sem falha (96,61%) contra apenas 339 com falha (3,39%). Essa proporção orientou todas as decisões metodológicas seguintes — desde a divisão estratificada entre treino e teste até a escolha das métricas de avaliação.

<img src="reports/readme_assets/fig_distribuicao_alvo.png" alt="Distribuição da variável-alvo Machine failure: 96,61% sem falha, 3,39% com falha" width="600">

> "O desbalanceamento identificado (apenas 3,39% de casos positivos) tem duas implicações diretas para as etapas seguintes: (i) a acurácia não deve ser utilizada de forma isolada como métrica de avaliação, uma vez que um modelo que sempre prevê 'sem falha' já acertaria 96,61% das observações sem aprender qualquer padrão útil; e (ii) a divisão entre conjuntos de treino e teste deve ser estratificada, de modo a preservar a proporção de falhas em ambos os conjuntos."
> — `reports/primeiras_impressoes.pdf`

### Outliers em Rotational speed por classe

A análise exploratória revelou que registros com falha apresentam proporção de outliers quase 4× maior do que registros sem falha, e em ambas as extremidades da distribuição — não só na cauda superior.

<img src="reports/readme_assets/fig_boxplot_rotational_speed.png" alt="Boxplot de Rotational speed, geral e por classe (com e sem falha)" width="700">

> "O grupo com falha apresenta caixa interquartil mais estreita (IQR = 95, contra 186 no grupo sem falha) e mediana inferior (1.365 rpm, contra 1.507 rpm), porém uma proporção de outliers quase quatro vezes maior (15,34% contra 4,00%). [...] no grupo com falha os valores atípicos ocorrem em ambas as extremidades da distribuição (abaixo de 1.200 rpm e acima de 2.000 rpm), enquanto no grupo sem falha concentram-se apenas na cauda superior."
> — `reports/primeiras_impressoes.pdf`

### Comparação de modelos (conjunto de teste)

Modelo final: **Random Forest**, escolhido por equilibrar recall da classe de falha e custo de falsos positivos (melhor F1-score, ROC-AUC e PR-AUC entre os modelos treinados).

| Modelo | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| Dummy Classifier | 0,000 | 0,000 | 0,000 | — | — |
| Regressão Logística | 0,204 | 0,912 | 0,333 | 0,934 | 0,446 |
| Árvore de Decisão | 0,450 | 0,853 | 0,589 | 0,886 | 0,804 |
| **Random Forest** | **0,887** | **0,809** | **0,846** | **0,964** | **0,849** |

<img src="reports/readme_assets/fig_curvas_roc_pr.png" alt="Curvas ROC e Precision-Recall dos três modelos treinados" width="700">

> "A Regressão Logística maximiza o recall isoladamente (91,2%, perdendo apenas 6 das 68 falhas do teste), mas ao custo de 242 falsos positivos, o equivalente a 12,5% de todos os equipamentos sem falha do teste sinalizados incorretamente para inspeção. Um volume de alarmes falsos dessa magnitude tende a gerar fadiga de alerta e corrói, na prática, a confiança da equipe de manutenção no modelo."
> — `reports/relatorio_final.pdf`

### Matriz de confusão — Random Forest (conjunto de teste, 2.000 registros)

<img src="reports/readme_assets/fig_matrizes_confusao.png" alt="Matrizes de confusão dos três modelos treinados no conjunto de teste" width="700">

| | Previsto: sem falha | Previsto: falha |
|---|---:|---:|
| **Real: sem falha** (1.932) | 1.925 | 7 |
| **Real: falha** (68) | 13 | 55 |

### Variáveis mais relevantes (Random Forest, importância por redução de impureza)

<img src="reports/readme_assets/fig_importancia_variaveis.png" alt="Importância das variáveis no modelo Random Forest" width="600">

| Variável | Importância |
|---|---:|
| Torque (Nm) | 0,205 |
| Velocidade de rotação (rpm) | 0,204 |
| Potência estimada (W) | 0,198 |
| Desgaste da ferramenta (min) | 0,132 |
| Diferença de temperatura processo-ar (K) | 0,087 |

> "Torque, Rotational speed e power dominam a importância do modelo, seguidos por Tool wear e temp_diff. Esse resultado é consistente com os mecanismos de falha por potência (PWF) e por dissipação de calor (HDF) identificados na análise exploratória."
> — `reports/relatorio_final.pdf`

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
