# Desafio Final do Workshop de Análise de Dados 25.2

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)


## 📜 Descrição Geral

Este repositório contém a coleção de projetos desenvolvidos como parte do desafio final do Workshop de Análise de Dados. O objetivo foi aplicar um ciclo completo de análise de dados em diferentes contextos de negócio, desde a modelagem e tratamento de dados (ETL) até à criação de dashboards interativos e o desenvolvimento de modelos preditivos com Machine Learning.

---

## 🚀 Projetos Desenvolvidos

O desafio foi dividido em quatro análises de caso distintas:

### 1. 📊 Análise de Risco de Crédito - Banco Box

* **Objetivo:** Desenvolver uma solução para ajudar o Banco Box a identificar clientes com maior risco de inadimplência.
* **Atividades Realizadas:**
    * **ETL:** Tratamento de dados nulos e criação da feature `relação_dívida/renda` para enriquecer a análise.
    * **Dashboard em Power BI:** Criação de um dashboard interativo para analisar o perfil dos clientes, com visuais como gráficos de cascata, anel e barras para comparar a saúde financeira entre os diferentes níveis de risco.
    * **Machine Learning:** Desenvolvimento de um modelo de classificação para prever o risco de crédito (`Baixo`, `Médio`, `Alto`) de novos clientes.

### 2. 💪 Análise de Clientes - Academia RedFit

* **Objetivo:** Conhecer melhor o perfil dos clientes da academia para direcionar campanhas de marketing e classificar os usuários em diferentes níveis de atividade física.
* **Atividades Realizadas:**
    * **ETL:** Padronização de categorias, tratamento de dados nulos e criação da feature `evolução_PGC` (Percentual de Gordura Corporal).
    * **Criação de Target:** Definição de uma nova variável alvo (`Sedentário`, `Ativo`, `Atleta`) com base em regras de negócio para refinar a classificação.
    * **Dashboard em Power BI:** Desenvolvimento de um painel com gráficos de pizza e barras para visualizar a distribuição dos clientes por perfil e sexo.
    * **Machine Learning:** Construção de um modelo para classificar automaticamente os clientes nos novos níveis de atividade.

### 3. 🩺 Análise Preditiva de Risco de Cancro - Prática Clínica

* **Objetivo:** Criar um modelo de Machine Learning de apoio à decisão para o Dr. João, pneumologista, para identificar pacientes com maior risco de cancro do pulmão.
* **Atividades Realizadas:**
    * **ETL:** Limpeza e padronização de dados clínicos, incluindo o tratamento de valores nulos e a validação do cálculo do `IMC`.
    * **Dashboard em Power BI:** Criação de visuais para análise clínica, como um gráfico de linha para observar a tendência da `saturação_oxigénio` por faixa etária e um gráfico de barras para a prevalência do risco.
    * **Machine Learning:** Implementação de um modelo de classificação binária (`Risco` vs. `Sem Risco`) para prever a probabilidade de um paciente desenvolver a doença.

### 4. 🚗 Modelagem de Dados - Concessionária VelozCar

* **Objetivo:** Estruturar a base de dados para um sistema de gestão de uma concessionária de aluguer de veículos.
* **Atividades Realizadas:**
    * **Modelo Conceitual:** Desenho do diagrama Entidade-Relacionamento (ER) para representar as principais entidades de negócio (`Cliente`, `Veículo`, `Aluguel`, etc.) e as suas relações.
    * **Modelo Lógico:** Tradução do modelo conceitual para um esquema lógico no MySQL Workbench, definindo tabelas, chaves primárias e estrangeiras.
    * **Script SQL:** Criação do script para a geração do banco de dados e inserção de dados de exemplo.

---

## 🛠️ Tecnologias Utilizadas

* **Análise e Manipulação de Dados:** Python, Pandas, NumPy
* **Machine Learning:** Scikit-learn
* **Visualização de Dados e BI:** Power BI, Matplotlib, Seaborn
* **Banco de Dados:** SQL, MySQL Workbench

---

## 📂 Estrutura do Repositório

Os ficheiros neste repositório estão organizados em pastas, cada uma correspondendo a um dos projetos acima. Dentro de cada pasta, encontrará:
* O conjunto de dados (`.csv`).
* O dashboard do Power BI (`.pbix`).
* O script de análise e modelo de Machine Learning (quando aplicável).
* A documentação de análise e os modelos de dados (quando aplicável).

---

## 👨‍💻 Autor

* **Arthur Trindade**
* [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/trindadearthur)
* [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arthur-cunha-trindade/)
* [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/4rthur_t/)
