<!-- ============================================================
  README do perfil: github.com/iarasimoes
  Fica no repositório PÚBLICO chamado "iarasimoes".
============================================================ -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0f172a,55%:6d28d9,100%:ec4899&text=Iara%20Sim%C3%B5es&fontColor=ffffff&fontSize=62&fontAlignY=38&desc=Business%20Intelligence%20%C2%B7%20Engenharia%20de%20Dados%20%C2%B7%20IA%20aplicada&descSize=19&descAlignY=60&animation=fadeIn" alt="Iara Simões" />

<a href="https://github.com/iarasimoes">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=1000&color=EC4899&center=true&vCenter=true&width=760&lines=Que+decis%C3%A3o+algu%C3%A9m+vai+tomar+com+esse+indicador%3F;Regra+de+neg%C3%B3cio+%E2%86%92+modelo+de+dados+%E2%86%92+dashboard;Agora+explorando+Engenharia+de+IA+%26+MLOps" alt="Typing SVG" />
</a>

<br/>

![Localização](https://img.shields.io/badge/📍_Belo_Horizonte-MG,_Brasil_🇧🇷-6d28d9?style=flat-square)
![Pós](https://img.shields.io/badge/Pós-Engenharia_de_IA_e_MLOps-ec4899?style=flat-square)
![PUC Minas](https://img.shields.io/badge/PUC_Minas-1e293b?style=flat-square)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-iara--simoes-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iara-simoes/)
[![Portfólio](https://img.shields.io/badge/Portfólio-iarasimoes.com.br-6d28d9?style=flat-square&logo=googlechrome&logoColor=white)](https://iarasimoes.com.br)

</div>

---

## 👋 Oi, eu sou a Iara Simões

Tenho **mais de 10 anos de experiência em tecnologia**, com **mais de 5 anos dedicados a BI e engenharia de dados**. Trabalho com **SQL, Python e Power BI** para transformar regras de negócio em modelos de dados, indicadores e dashboards.

Gosto de começar com uma pergunta simples:

> 💡 **Que decisão alguém vai tomar com esse indicador?**

Em um painel de vendas, por exemplo, faz diferença distinguir quem acabou de entrar na equipe de quem já passou do período de adaptação. É esse tipo de detalhe que procuro **entender, validar com a área e documentar**.

Na **pós-graduação em Engenharia de Inteligência Artificial e MLOps na PUC Minas**, estou explorando como aplicar esse mesmo cuidado à **validação de respostas de agentes de IA** e ao **acompanhamento de modelos**.

---

## 🧭 Meu caminho

```mermaid
flowchart LR
    A["📊 Business<br/>Intelligence"] --> B["🏗️ Engenharia<br/>de Dados"]
    B --> C["🛡️ Governança<br/>e Compliance"]
    C --> D["🤖 IA aplicada<br/>e MLOps"]
    D --> E["👩‍💼 Liderança em<br/>dados e IA"]

    style A fill:#1e293b,stroke:#6d28d9,color:#fff
    style B fill:#1e293b,stroke:#6d28d9,color:#fff
    style C fill:#1e293b,stroke:#a78bfa,color:#fff
    style D fill:#6d28d9,stroke:#ec4899,color:#fff
    style E fill:#ec4899,stroke:#ec4899,color:#fff
```

---

## 🚀 Projetos em destaque

<div align="center">

![Status](https://img.shields.io/badge/status-🚧_em_evolução-f59e0b?style=for-the-badge)
![Fins](https://img.shields.io/badge/fins-🎓_didáticos-6d28d9?style=for-the-badge)

</div>

> 🎓 **Estes projetos são de estudo e estão em evolução constante.** Foram feitos com **fins didáticos**, para praticar conceitos de dados e IA com dados simulados, e continuam recebendo melhorias conforme eu avanço na pós. Pense neles como um **laboratório aberto**, não como produtos finalizados.

<br/>

### ⭐ [DocFlux](https://github.com/iarasimoes/docflux-mlops-pipeline) · projeto mais recente
![Projeto final](https://img.shields.io/badge/PUC_Minas-projeto_final-ec4899?style=flat-square) ![Em grupo](https://img.shields.io/badge/👥-em_grupo-1e293b?style=flat-square) ![Didático](https://img.shields.io/badge/🎓-didático-6d28d9?style=flat-square)

**Como fazer a triagem de documentos sem duplicar resultados e sem aprovar o que ainda está em dúvida?**
Um pipeline que recebe PDFs, reconhece cópias pelo conteúdo, processa os documentos novos em camadas **Bronze, Silver e Gold** e classifica cada um com um modelo de machine learning. Casos duvidosos vão para **revisão humana**, e arquivos com erro de leitura vão para **quarentena**. O **Prefect** orquestra os fluxos, o **MLflow** versiona o modelo e um portal em **Streamlit** permite revisar e acompanhar tudo.

```mermaid
flowchart LR
    A["📄 PDF"] --> B{"Conteúdo<br/>já visto?"}
    B -- "sim" --> C["🔁 Conta como<br/>repetido"]
    B -- "não" --> D["🥉 Bronze"]
    D --> E["🥈 Silver"]
    E -- "erro de leitura" --> F["🚫 Quarentena"]
    E --> G{"Classificação<br/>atende aos critérios?"}
    G -- "não" --> H["👩‍💻 Revisão<br/>humana"]
    G -- "sim" --> I["🥇 Gold"]

    style D fill:#78350f,stroke:#b45309,color:#fff
    style E fill:#334155,stroke:#94a3b8,color:#fff
    style I fill:#854d0e,stroke:#facc15,color:#fff
    style G fill:#6d28d9,stroke:#ec4899,color:#fff
```

`Python` `Prefect` `MLflow` `scikit-learn` `Streamlit` `SQLite` `Docker Compose`

🎬 [Vídeo de demonstração](https://youtu.be/tUSd4YP_IAs) · 📑 [Relatório acadêmico](https://github.com/iarasimoes/docflux-mlops-pipeline/blob/HEAD/DocFlux_Academico.pdf)

<sub>Projeto final de Orquestração de Workflow, desenvolvido com Heraldo Daniel Rodrigues Moraes e Igor Yuri Joseph da Silva. Usa somente dados sintéticos.</sub>

<br/>

### 🏗️ [Smart Retail Lakehouse](https://github.com/iarasimoes/smart-retail-lakehouse-azure)
![Em evolução](https://img.shields.io/badge/🚧-em_evolução-f59e0b?style=flat-square) ![Didático](https://img.shields.io/badge/🎓-didático-6d28d9?style=flat-square)

**Como transformar dados brutos de varejo em uma base para análise de vendas?**
Organizei o processamento em camadas **Bronze, Silver e Gold** no Azure Databricks e usei **modelagem dimensional** para estruturar os dados de análise.

```mermaid
flowchart LR
    A["🛒 Dados brutos<br/>de varejo"] --> B["🥉 Bronze<br/>dado cru"]
    B --> C["🥈 Silver<br/>limpo e validado"]
    C --> D["🥇 Gold<br/>modelo dimensional"]
    D --> E["📈 Análise<br/>de vendas"]

    style B fill:#78350f,stroke:#b45309,color:#fff
    style C fill:#334155,stroke:#94a3b8,color:#fff
    style D fill:#854d0e,stroke:#facc15,color:#fff
    style E fill:#6d28d9,stroke:#ec4899,color:#fff
```

`Azure Databricks` `Delta Lake` `Unity Catalog` `MLflow`

<br/>

### 🤖 [Enterprise Analytics Copilot](https://github.com/iarasimoes/enterprise-analytics-copilot)
![Em evolução](https://img.shields.io/badge/🚧-em_evolução-f59e0b?style=flat-square) ![Didático](https://img.shields.io/badge/🎓-didático-6d28d9?style=flat-square)

**Como deixar alguém perguntar aos dados em linguagem natural, com segurança?**
Construí um agente que recebe perguntas em linguagem natural, gera consultas SQL e usa os resultados do PostgreSQL para responder. O modelo roda **localmente com Ollama**. Se a consulta falha na validação, o agente **volta à etapa de geração** antes de tentar executá-la.

```mermaid
flowchart LR
    A["💬 Pergunta"] --> B["SQL<br/>Generator"]
    B --> C{"Validator"}
    C -- "✅ válida" --> D["Executor<br/>(PostgreSQL)"]
    C -. "❌ falhou" .-> B
    D --> E["Formatter"]
    E --> F["Answer<br/>Generator"]
    F --> G["✅ Resposta"]

    style C fill:#6d28d9,stroke:#ec4899,color:#fff
    style G fill:#ec4899,stroke:#ec4899,color:#fff
```

`Python` `LangGraph` `LangChain` `Ollama` `PostgreSQL` `Docker`

<br/>

### 🛡️ [Corporate Risk & Compliance Dashboard](https://github.com/iarasimoes/corporate-risk-compliance-dashboard)
![Em evolução](https://img.shields.io/badge/🚧-em_evolução-f59e0b?style=flat-square) ![Didático](https://img.shields.io/badge/🎓-didático-6d28d9?style=flat-square)

**Quais situações de risco merecem uma investigação?**
Desenvolvi um painel para acompanhar indicadores de risco corporativo e identificar situações que merecem investigação. O projeto reúne minha **experiência em BI** e minha **formação em compliance e governança corporativa**.

`Python` `Streamlit` `Análise de riscos`

---

## 🛠️ Como trabalho com dados

<div align="center">

| 📊 BI e analytics | 🏗️ Engenharia de dados | 🛡️ Governança |
|:---|:---|:---|
| Defino indicadores com as áreas de negócio, construo **modelos dimensionais** e desenvolvo dashboards com **Power BI, DAX e Power Query**. | Uso **SQL e Python** para integrar fontes, transformar dados e validar resultados. Trabalho com ferramentas como **Trino, SQL Server e Databricks**. | Documento a **origem dos dados**, as **regras de cálculo** e os **critérios de validação**, para que outras pessoas consigam conferir os resultados. |

</div>

---

## 🛠️ Stack

<div align="center">

![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Trino](https://img.shields.io/badge/Trino-DD00A1?style=for-the-badge&logo=trino&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Prefect](https://img.shields.io/badge/Prefect-024DFD?style=for-the-badge&logo=prefect&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

</div>

---

## 🌱 O que estou praticando

Nos laboratórios da pós, estou aprofundando:

| Ferramenta | Para quê |
|:---:|:---|
| 🐳 **Docker e Kubernetes** | executar aplicações de forma reproduzível |
| 🌀 **Apache Airflow e Prefect** | orquestrar pipelines |
| 📈 **MLflow** | comparar experimentos e versionar modelos |

Também tenho interesse em **liderar equipes de dados e IA**. Meu MBA em Compliance e Governança Corporativa influencia uma das perguntas que quero investigar nessa área:

> 🔎 **Quando um agente recomenda uma ação, como podemos reconstruir o caminho que levou àquela resposta?**

---

## 🤝 Vamos conversar?

Estou aberta a oportunidades em **BI, analytics e engenharia de dados**, especialmente em projetos que envolvam **automação e IA aplicada**. Se você também trabalha com esses temas, **me chame no LinkedIn**.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Me_chame_aqui-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iara-simoes/)
[![Portfólio](https://img.shields.io/badge/Portfólio-iarasimoes.com.br-ec4899?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iarasimoes.com.br)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:ec4899,55%:6d28d9,100%:0f172a" alt="" />

</div>
