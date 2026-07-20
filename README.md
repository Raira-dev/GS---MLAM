# GS - MLAM | Classificação de Nível de Vagas com Machine Learning

## 📖 Sobre o Projeto

Este repositório contém o código-fonte e os arquivos utilizados para a atividade **GS - MLAM**, cujo objetivo é desenvolver um modelo de **Machine Learning** capaz de classificar vagas da área de Ciência de Dados em três níveis profissionais:

- 👨‍💻 Júnior
- 👩‍💼 Pleno
- 👨‍💼 Sênior

A classificação é realizada utilizando as habilidades (skills) exigidas nas vagas, aplicando técnicas de pré-processamento de dados e um modelo de **Regressão Logística Multiclasse**.

---

## 🎯 Objetivo

Treinar um modelo de classificação que receba como entrada as habilidades exigidas em uma vaga e seja capaz de prever o nível profissional correspondente.

---

## 🛠️ Tecnologias Utilizadas

- Python 3
- Pandas
- Scikit-learn

---

## 📂 Estrutura do Projeto

```
├── GS - MLAM.py
├── job_skills.csv
├── job_postings.csv
├── job_posting_urls.csv
├── README.md
```

> **Observação:** O arquivo **`job_summary.csv`** não foi incluído neste repositório porque seu tamanho excede o limite permitido pelo GitHub.

---

## 📊 Base de Dados

Foi utilizada a base de dados pública disponível no Kaggle:

**Data Science Job Postings & Skills**

https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills

Todos os arquivos utilizados na atividade podem ser encontrados nesse link, incluindo o arquivo **`job_summary.csv`**, que não está presente neste repositório devido ao seu tamanho.

---

## ⚙️ Como o Projeto Funciona

O projeto é dividido nas seguintes etapas:

### 1. Carregamento dos Dados

O arquivo `job_skills.csv` é carregado utilizando o Pandas.

---

### 2. Criação do Target (y)

O nível da vaga é identificado automaticamente a partir do link da vaga (`job_link`).

As regras utilizadas são:

- **Sênior**
  - senior
  - sr
  - principal
  - lead
  - manager
  - director

- **Júnior**
  - junior
  - jr
  - intern
  - trainee
  - co-op

- **Pleno**
  - qualquer vaga que não se enquadre nas categorias anteriores.

---

### 3. Preparação das Features (X)

As habilidades da vaga são convertidas para listas e transformadas em variáveis binárias utilizando o **MultiLabelBinarizer**, onde cada habilidade recebe um valor:

- 1 → habilidade presente
- 0 → habilidade ausente

---

### 4. Treinamento

Os dados são separados em:

- 70% Treinamento
- 30% Teste

Em seguida é treinado um modelo de:

- Regressão Logística Multiclasse (Multinomial Logistic Regression)

---

### 5. Avaliação

Após o treinamento, o modelo realiza previsões sobre o conjunto de teste.

As métricas apresentadas são:

- Acurácia
- Precision
- Recall
- F1-score
- Classification Report

---

## ▶️ Como Executar

### 1. Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

---

### 2. Instale as dependências

```bash
pip install pandas scikit-learn
```

---

### 3. Coloque os arquivos CSV na mesma pasta do projeto

É necessário possuir:

- job_skills.csv
- job_postings.csv
- job_posting_urls.csv

Caso deseje utilizar a base completa, também faça o download de:

- job_summary.csv

---

### 4. Execute o programa

```bash
python "GS - MLAM.py"
```

---

## 📈 Saída Esperada

Ao executar o código serão exibidos:

- Quantidade de dados de treino
- Quantidade de dados de teste
- Acurácia do modelo
- Relatório completo de classificação contendo Precision, Recall e F1-Score para cada classe (Júnior, Pleno e Sênior).

---

## 📌 Observações

O arquivo **`job_summary.csv`** não foi adicionado a este repositório porque seu tamanho ultrapassa o limite de upload do GitHub.

Todos os arquivos originais da base de dados podem ser obtidos gratuitamente através do Kaggle:

https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills

---

## Autores
Projeto desenvolvido para a atividade **GS - MLAM** utilizando técnicas de Machine Learning para classificação de vagas da área de Ciência de Dados.
