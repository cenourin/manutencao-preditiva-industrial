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
│   ├── 02_limpeza_e_analise_exploratoria.ipynb   (em andamento)
│   └── 03_modelagem_e_avaliacao.ipynb            (em andamento)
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
- [ ] Notebook 03 — modelagem e avaliação (baseline, Regressão Logística, Árvore de Decisão/Random Forest, validação cruzada, matriz de confusão, análise de falsos negativos)
- [ ] Armazenamento do dataset bruto em Google Cloud Storage
- [ ] Geração de relatório executivo com IA generativa (prompt estruturado, sem fine-tuning)

Resultados e métricas serão adicionados a este README conforme os experimentos forem concluídos.

## Limitações

O dataset é sintético e pode não representar todas as condições de uma indústria real; correlação não implica causalidade; o modelo não substitui avaliação técnica especializada.

## Autor

**Bruno Ribeiro da Silveira** — Graduando em Ciência da Computação, Instituto Federal de Goiás — Câmpus Anápolis.
