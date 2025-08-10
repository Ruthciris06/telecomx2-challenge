# 📊 Previsão de Evasão de Clientes - Telecom X

## 📌 Visão Geral
Este projeto tem como objetivo desenvolver modelos preditivos para identificar clientes da **Telecom X** com maior probabilidade de cancelar seus serviços (churn).  
Ao antecipar esse risco, a empresa pode agir preventivamente, aumentando a retenção, melhorando a satisfação e reduzindo perdas financeiras.

---

## 🎯 Objetivos do Projeto
- 🛠 **Preparar e tratar os dados** para análise e modelagem.
- 📈 **Analisar correlações** e selecionar as variáveis mais relevantes.
- 🤖 **Treinar e avaliar modelos de machine learning** para previsão de churn.
- 🔍 **Interpretar resultados** e identificar os fatores mais influentes na evasão.
- 📊 **Gerar insights estratégicos** para ações de retenção.

---

## 🛠 Tecnologias e Bibliotecas Utilizadas
- **Python** (Pandas, NumPy)
- **Scikit-learn** (modelos, métricas e pré-processamento)
- **XGBoost** (boosting de gradiente)
- **Matplotlib** & **Seaborn** (visualização)
- **Jupyter Notebook** (desenvolvimento e análise)

---

## 📂 Metodologia
1. **Pré-processamento**  
   Limpeza, tratamento de valores ausentes, codificação de variáveis categóricas (One-Hot Encoding) e normalização para modelos sensíveis à escala.
   
2. **Análise Exploratória (EDA)**  
   Visualizações gráficas e matriz de correlação para entender padrões e relações.

3. **Modelagem**  
   Treinamento de múltiplos modelos como:
   - Regressão Logística
   - KNN
   - Random Forest
   - XGBoost
   - SVM

4. **Avaliação**  
   Comparação de desempenho usando:
   - Acurácia
   - Precisão
   - Recall
   - F1-score
   - Matriz de confusão

5. **Interpretação e Insights**  
   Identificação de variáveis críticas e sugestões estratégicas.

---

## 📊 Principais Resultados
- 📌 Variáveis como **tipo de contrato**, **tempo de permanência** e **valor da fatura mensal** foram altamente relevantes.
- 📈 Modelos de machine learning alcançaram alta capacidade preditiva.
- 💡 Insights estratégicos para campanhas personalizadas e ações preventivas.

---

## 🚀 Como Executar
```bash
# 1. Clone o repositório
git clone https://github.com/Ruthciris06/telecomx2-challenge.git

# 2. Acesse a pasta do projeto
cd telecom-x-churn

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Abra o notebook
jupyter notebook notebook.ipynb.
```
---

🖋️ Autor: Ruthciris06
