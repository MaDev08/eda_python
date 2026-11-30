Aqui está o README completo atualizado. A imagem aparece na seção **Faturamento por país**. Também deixei os arquivos juntos em [README.md](C:/Users/Mateu/Documents/Codex/2026-11-30/c-users-mateu-downloads-faturamento-por/outputs/README.md) e [images/faturamento_por_pais.svg](C:/Users/Mateu/Documents/Codex/2026-11-30/c-users-mateu-downloads-faturamento-por/outputs/images/faturamento_por_pais.svg).

~~~markdown
<div align="center">

# 📊 SALES DATA ANALYSIS

### Exploratory Data Analysis with Python

Explorando dados de vendas para identificar padrões, comparar resultados e transformar dados em informação.

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

</div>

---

## 📌 Sobre o projeto

Este projeto foi desenvolvido com o objetivo de praticar os fundamentos de **Análise Exploratória de Dados (EDA)** utilizando Python e Pandas.

A partir de uma base de dados de vendas, foram realizadas etapas de inspeção, limpeza, transformação, análise estatística e exploração de padrões.

O foco principal foi desenvolver o raciocínio analítico e compreender como diferentes operações podem revelar informações relevantes em uma base de dados.

> 💡 **Learning Project:** projeto de caráter educacional, desenvolvido para consolidar conhecimentos em Python, manipulação de dados e estatística descritiva.

---

## 📊 Dataset Overview

A base `Sales.csv` reúne informações sobre vendas, produtos, vendedores, países, datas e quantidade de caixas enviadas.

<div align="center">

| 3.282 | 6 | 22 | 25 |
|:---:|:---:|:---:|:---:|
| **Registros** | **Países** | **Produtos** | **Vendedores** |

</div>

| Característica | Descrição |
|---|---|
| Período | Janeiro/2022 – Agosto/2024 |
| Colunas | 6 |
| Caixas enviadas | 540.437 |
| Valores ausentes | 0 |

### Estrutura dos dados

| Coluna | Descrição |
|---|---|
| `Sales Person` | Vendedor responsável |
| `Country` | País da venda |
| `Product` | Produto comercializado |
| `Date` | Data da venda |
| `Amount` | Valor da venda |
| `Boxes Shipped` | Quantidade de caixas enviadas |

---

## 🛠️ Tecnologias

| Tecnologia | Utilização |
|---|---|
| **Python** | Linguagem principal |
| **Pandas** | Manipulação, limpeza e análise dos dados |
| **Jupyter Notebook** | Desenvolvimento e documentação |
| **Matplotlib** | Visualização de dados |

---

## 🔎 Etapas da análise

O projeto foi estruturado em cinco etapas:

### 01. Data Inspection
- Leitura do arquivo CSV.
- Análise da estrutura do DataFrame.
- Verificação de colunas, tipos de dados e valores ausentes.

### 02. Data Cleaning
- Conversão da coluna `Date` para formato `datetime`.
- Tratamento da coluna `Amount`.
- Remoção de símbolos monetários e separadores de milhar.
- Conversão dos valores para tipo numérico.

### 03. Descriptive Statistics
Aplicação de medidas estatísticas para compreender a distribuição dos dados:

- Soma (`sum`)
- Média (`mean`)
- Mediana (`median`)
- Desvio padrão (`std`)
- Variância (`var`)
- Valor mínimo (`min`)
- Valor máximo (`max`)

### 04. Data Analysis
Exploração dos dados utilizando agrupamentos e ordenações:

- Faturamento por país.
- Faturamento por vendedor.
- Faturamento por produto.
- Análise por ano e mês.

### 05. Data Visualization
Utilização de gráficos para facilitar a interpretação dos resultados e identificar padrões.

---

## 📈 Principais resultados

### Indicadores gerais

| Métrica | Resultado |
|---|---:|
| **Faturamento total** | **$19,791,571.86** |
| Média por venda | $6,030.34 |
| Mediana | $5,225.50 |
| Desvio padrão | $4,393.98 |
| Maior venda | $26,170.95 |
| Menor venda | $7.00 |

### 🌎 Faturamento por país

O agrupamento por país permitiu comparar o faturamento acumulado em cada mercado.

<div align="center">

<img src="images/faturamento_por_pais.svg" alt="Gráfico de faturamento por país" width="720">

<sub>Faturamento acumulado por país — Sales Dataset</sub>

</div>

**Destaques:**

- 🥇 **Australia:** $3,646,444.35
- **United Kingdom:** $3,365,388.90
- **India:** $3,343,730.83
- **USA:** $3,313,858.09
- **Canada:** $3,078,495.65
- **New Zealand:** $3,043,654.04

### 📦 Análise por produto

O produto com maior faturamento acumulado foi:

**Smooth Sliky Salty — $1,120,201.09**

### 📅 Evolução temporal

Para comparar os resultados de cada ano de maneira equivalente, foram considerados os meses de janeiro a agosto.

| Ano | Faturamento | Crescimento |
|:---:|---:|---:|
| 2022 | $6,183,625.00 | — |
| 2023 | $6,643,377.96 | +7.44% |
| 2024 | $6,964,568.90 | +4.83% |

Os resultados demonstram crescimento do faturamento nos períodos comparados.

---

## 🧠 Principais aprendizados

Durante o desenvolvimento, pratiquei conceitos importantes para trabalhar com dados:

- **Data Types:** compreender a importância dos tipos de dados para realizar operações corretamente.
- **Data Cleaning:** preparar informações antes de iniciar uma análise.
- **Filtering:** selecionar registros de acordo com condições específicas.
- **GroupBy:** agrupar dados para comparar diferentes categorias.
- **Sorting:** ordenar resultados para identificar maiores e menores valores.
- **Descriptive Statistics:** utilizar medidas estatísticas para compreender os dados.
- **Datetime:** trabalhar com datas e extrair informações temporais.

---

## 🚀 Próximas melhorias

Algumas possibilidades para evoluir o projeto:

- Investigar a relação entre quantidade de caixas enviadas e faturamento.
- Calcular o faturamento médio por caixa.
- Analisar possíveis outliers.
- Investigar padrões de sazonalidade.
- Desenvolver um dashboard interativo com os principais indicadores.

---

## ▶️ Como executar

### 1. Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

### 2. Instale as dependências

```bash
pip install pandas matplotlib jupyter
```

### 3. Execute o notebook

```bash
jupyter notebook eda.ipynb
```

Certifique-se de manter o arquivo `Sales.csv` na mesma pasta do notebook.

---

## 📁 Estrutura do projeto

```text
Sales-Data-Analysis/
│
├── eda.ipynb
├── Sales.csv
├── README.md
│
└── images/
    └── faturamento_por_pais.svg
```

---

<div align="center">

### 📚 Learning by doing.

Desenvolvido para praticar Python, Pandas e os fundamentos de Análise Exploratória de Dados.

**Exploring data. Finding patterns. Building knowledge.**

</div>
~~~
