![Rudolph Peterside, data engineer who builds AI products](images/banner.svg)

I build the whole path from raw data to something people use: pipelines, warehouse models, APIs and the AI features on top. I care most about answers you can check.

**[LinkedIn](https://www.linkedin.com/in/rudolph-peterside)** · **[Email](mailto:dolphpeterside@gmail.com)** · Port Harcourt, Nigeria, working remotely

## Featured project: Frannie AI

A CRM for small service businesses. AI reads each sales enquiry and drafts a reply, and a person approves it before anything is sent. An hourly pipeline is set up to load the data into a warehouse, which feeds the analytics page below.

![Frannie AI analytics page with conversion figures, a weekly chart and a sales funnel](images/frannie-ai.png)

- **Data:** incremental loads, dbt models with 38 data tests, and an hourly Airflow schedule
- **AI:** checked outputs and human approval on every reply
- **Privacy:** no emails, phone numbers or messages reach the warehouse
- **Quality:** 115 API tests, run automatically with the pipeline and web checks

*Python, FastAPI, PostgreSQL, dbt, Airflow, Next.js, TypeScript.* The figures shown are demo data. The code is private for now, and I'm happy to walk you through it.

## More projects

### [SupportWise](https://github.com/Dolphinator7/supportwise-dashboard)

A support team dashboard that answers plain-English questions, shows the SQL behind every number and says when it can't answer. *Streamlit, FastAPI, SQL*

[![SupportWise dashboard with four key figures and charts](images/supportwise.png)](https://github.com/Dolphinator7/supportwise-dashboard)

### [RAG pipeline](https://github.com/Dolphinator7/Rag-pipeline)

Answers questions from your documents and lists its sources. It includes a small test that measures how often the search finds the right document. *FAISS, SentenceTransformers*

### [NYC taxi pipeline](https://github.com/Dolphinator7/nyc-taxi-pipeline)

Loads over a million taxi trips a month into PostgreSQL, removes impossible records and fails loudly when data is missing. *Airflow, PostgreSQL, Docker*

## Tools I use

| Area | Tools |
| --- | --- |
| Languages | Python, SQL, TypeScript |
| Data | Airflow, dbt, BigQuery, Snowflake, PostgreSQL |
| AI | RAG, embeddings, tool calling, output evaluation |
| Backend and infrastructure | FastAPI, Docker, Terraform, Google Cloud, GitHub Actions |
