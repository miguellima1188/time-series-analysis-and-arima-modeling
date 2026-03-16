# Formação Cientista de Dados Sênior - Trilha de 8 Semanas
## Semana 5: Séries Temporais e Estacionariedade

Este repositório documenta a quebra da premissa de independência (dados i.i.d.) e a introdução à modelagem matemática do tempo. O foco foi diagnosticar a estrutura temporal de um dado e transformá-lo para possibilitar previsões robustas.

### 📝 Visão Geral
Dados temporais possuem "memória" (autocorrelação). Modelos clássicos de Machine Learning falham ao ignorar a ordem dos eventos. Nesta semana, focamos em ler a "radiografia" temporal dos dados, isolar a inércia do passado (AR) e o impacto de choques externos (MA), unificando tudo na arquitetura ARIMA.

---

### 🟦 Diagnóstico Temporal e Arquitetura ARIMA
**Status:** Concluído ✅

#### 🎯 Objetivos Técnicos:
- Compreender e testar a **Estacionariedade** matemática utilizando o Teste Dickey-Fuller Aumentado (ADF).
- Interpretar correlogramas **ACF (Autocorrelação)** e **PACF (Autocorrelação Parcial)** para diagnosticar as ordens $p$ e $q$.
- Entender a função de "Integração" (parâmetro $d$) no modelo clássico **ARIMA**, isolando a complexidade da diferenciação manual.
- Extrair previsões fora da amostra (forecasting) e avaliar a significância estatística dos lags temporais através dos p-valores dos coeficientes.

#### 📊 Dataset Utilizado:
- **US Macroeconomic Data (statsmodels):** Série temporal do *Consumer Price Index* (CPI).
- **Contexto:** Transformar uma série não-estacionária de preços com tendência de alta em uma série estacionária de Inflação (velocidade de variação) para prever o choque macroeconômico trimestral.

#### 🛠️ Implementações Realizadas:
- [x] Transformação logarítmica e diferenciação de primeira ordem (`.diff()`).
- [x] Execução e interpretação de testes de Raiz Unitária (ADF Test).
- [x] Plotagem de gráficos de diagnóstico temporal (ACF / PACF).
- [x] Treinamento de modelo `ARIMA(2, 0, 1)` e extração de previsões para 3 trimestres futuros.

#### 🧠 Principais Insights:
- **A Ilusão do Preço vs. A Realidade da Variação:** Modelar o valor absoluto com tendência gera regressões espúrias. A estacionariedade é alcançada modelando a *variação* (diferença) entre os instantes de tempo.
- **O Raio-X do Tempo:** O gráfico PACF revelou quantitativamente quantos "passos para trás" carregam um efeito direto e exclusivo sobre o presente, base fundamental para não cometer *overfitting* temporal (escolhendo o "p" correto).
- **Ruído Branco como Objetivo:** O objetivo final de qualquer modelo de série temporal é extrair todo o sinal (padrão) matemático, deixando nos resíduos (erros) apenas ruído branco: um caos perfeitamente aleatório, estacionário e impossível de ser previsto.