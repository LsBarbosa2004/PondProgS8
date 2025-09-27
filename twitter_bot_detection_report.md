# Relatório do Projeto – Detecção de Bots no Twitter

**Data:** 2025-09-27

## 1. Problema e Contexto
- Objetivo: classificar contas como bot ou humano.
- Fonte dos dados: Kaggle – Twitter Bot Detection Dataset.
- Importância: integridade da plataforma e combate à desinformação.

## 2. Dados
- Esquema: veja `artifacts/eda_summary.json`.
- Variável alvo: detectada automaticamente ou configurada.
- Balanceamento: representado no gráfico e salvo no JSON.
- Pré-processamento: imputação, normalização, TF-IDF, remoção de colunas de alta cardinalidade.

## 3. Metodologia
- Pipeline: ColumnTransformer (numéricos + TF-IDF) → Classificador.
- Modelos: Regressão Logística balanceada e Gradient Boosting.
- Validação cruzada estratificada (cv=5), métrica principal PR-AUC.

## 4. Resultados
- Melhores parâmetros e score médio em `artifacts/metrics.json`.
- Métricas: ROC-AUC, PR-AUC, F1, Precisão, Recall.
- Curvas ROC e Precision-Recall geradas no notebook.

## 5. Discussão
- Desbalanceamento → foco em PR-AUC.
- Cuidado com vazamento (screen_name, id, etc.).
- Limitações: possíveis vieses, necessidade de holdout real.

## 6. Conclusão
- Modelo baseline competitivo para detecção de bots.
- Futuro: tuning avançado, embeddings (BERT), features temporais/rede.

## 7. Reprodutibilidade
- Execução: rodar células do notebook `twitter_bot_detection_code_only.ipynb`.
- Artefatos: `metrics.json`, `cv_results.csv`, `eda_summary.json`, modelo persistido em `models/`.


## 8. Estrutura de Pastas do Projeto

```
.
├── data/                      # Coloque aqui o CSV do Kaggle
├── models/                    # Modelos salvos (.joblib)
├── artifacts/                 # Métricas, EDA, resultados de CV, predições
│   ├── metrics.json
│   ├── cv_results.csv
│   ├── eda_summary.json
│   └── predictions.csv
├── twitter_bot_detection_code_only.ipynb   # Notebook principal (código)
└── twitter_bot_detection_report.md          # Relatório/documentação
```


## 9. Arquivos de Dados Incluídos

**CSVs detectados:**
- `data/bot_detection_data.csv`
- `data/._bot_detection_data.csv`
