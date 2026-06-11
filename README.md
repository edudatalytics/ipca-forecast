# 📈 Previsão do IPCA Brasileiro

Projeto completo de Machine Learning para previsão da inflação brasileira (IPCA),
comparando XGBoost, SARIMA e um modelo Ensemble — com dashboard interativo no Power BI.

---

## 📊 Resultados

| Modelo | MAE | RMSE | MAPE |
|---|---|---|---|
| **XGBoost** | **0.0617** | **0.0936** | **38.67%** |
| Ensemble | 0.0880 | 0.1180 | 52.06% |
| SARIMA | 0.1952 | 0.2319 | 100.26% |

> O XGBoost superou os demais modelos em todas as métricas **sem nenhum tuning de hiperparâmetros**.

---

## 🗂️ Estrutura do Projeto

```
ipca-forecast/
│
├── analise.ipynb          # Pipeline completo — coleta, EDA, modelos, exportação
├── ipca.pbix              # Dashboard Power BI
├── ipca_historico.csv     # Série histórica IPCA + Selic + Câmbio (1995–2026)
├── previsoes_ipca.csv     # Previsões vs real (últimos 12 meses)
└── metricas_modelos.csv   # Comparação de métricas dos 3 modelos
```

---

## 🔬 Pipeline

```
API Banco Central → EDA → Detecção de Outliers (IQR + Winsorização)
        ↓
Feature Engineering (25 features: lags, médias móveis, Selic, câmbio)
        ↓
Split Temporal (treino: 1996–2025 | teste: Mai/2025–Abr/2026)
        ↓
XGBoost    +    SARIMA    →    Ensemble Ponderado
        ↓
Métricas Finais → CSVs → Dashboard Power BI
```

---

## 📋 Dataset

- **Fonte:** API pública do Banco Central do Brasil (SGS)
- **Séries coletadas:**
  - IPCA mensal (série 433)
  - Taxa Selic mensal (série 4189)
  - Câmbio USD/BRL mensal (série 3696)
- **Período:** Janeiro/1995 a Abril/2026
- **Amostras:** 376 meses

---

## ⚙️ Feature Engineering

| Grupo | Features | Descrição |
|---|---|---|
| Temporais | `ano`, `mes`, `trimestre` | Sazonalidade e tendência |
| Lags IPCA | `lag_1` a `lag_12` | Valores passados da inflação |
| Média móvel | `media_movel_3`, `media_movel_6` | Tendência recente |
| Volatilidade | `std_movel_3`, `std_movel_6` | Instabilidade recente |
| Extremos | `max_movel_3`, `min_movel_3` | Picos e vales recentes |
| Selic | `selic_lag_1`, `selic_lag_3` | Efeito defasado dos juros |
| Câmbio | `cambio_lag_1`, `cambio_lag_3` | Efeito defasado do dólar |

---

## 💡 Principais aprendizados

- **Outliers importam** — a winsorização dos 17 meses extremos reduziu o MAE em 40%
- **Feature engineering supera modelos complexos** — XGBoost com boas features venceu SARIMA
- **`media_movel_3` foi a feature mais importante** (50% do peso no XGBoost)
- **MAPE é enganoso** em séries com valores próximos de zero — MAE é mais confiável aqui
- **Ensemble nem sempre vence** — quando um modelo é muito pior, ele contamina a combinação

---

## ▶️ Como executar

```bash
# 1. Clone o repositório
git clone https://github.com/edudatalytics/ipca-forecast.git
cd ipca-forecast

# 2. Ative o ambiente
conda activate base

# 3. Instale as dependências
pip install pandas numpy matplotlib seaborn requests xgboost statsmodels scikit-learn jupyter

# 4. Execute o notebook
jupyter notebook analise.ipynb

# 5. Abra o dashboard
# Abra o arquivo ipca.pbix no Power BI Desktop
```

---

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3.13-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0-orange)
![Statsmodels](https://img.shields.io/badge/Statsmodels-0.14-green)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Pandas](https://img.shields.io/badge/Pandas-2.0-red)

---

## 👤 Autor

**Eduardo Matos**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-eduardo--matos-blue)](https://linkedin.com/in/matos-eduardo)
[![GitHub](https://img.shields.io/badge/GitHub-edudatalytics-black)](https://github.com/edudatalytics)
