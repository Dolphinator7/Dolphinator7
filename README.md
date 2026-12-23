![Rudolph Peterside, AI engineer with a data engineering background](images/banner.svg)

I'm an AI engineer who also builds the data side: pipelines, warehouse models, APIs and the AI features on top. I care most about answers you can check.

**[LinkedIn](https://www.linkedin.com/in/rudolph-peterside)** · **[Email](mailto:dolphpeterside@gmail.com)** · Port Harcourt, Nigeria, working remotely

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/steps-dark.svg">
  <img src="images/steps-light.svg" alt="How I build: collect, check, model, answer, then a person approves">
</picture>

## Featured project: [AtlasOps](https://github.com/Dolphinator7/ai-automation-platform)

A platform for automating routine work with AI while keeping people in charge. Risky steps pause until a second person approves them, and AI answers are scored against known results.

[![AtlasOps showing a high-risk refund step waiting for approval](images/atlasops.png)](https://github.com/Dolphinator7/ai-automation-platform)

- **Reliable:** a job queue with retries, so another worker can pick up if one stops
- **Tested AI:** accuracy, precision, recall and F1, with a minimum score to pass
- **Secure:** encrypted credentials, signed webhooks, roles and rate limits
- **Checked:** 225 API tests, run automatically on every change

*Python, FastAPI, PostgreSQL, Next.js, TypeScript*

## More projects

### [Franny Clinical Coding](https://github.com/Dolphinator7/franny-clinical-coding)

Helps medical coders turn clinical notes into ICD-10 codes. It shows the evidence for each suggestion, and a coder and a reviewer make the final decision. All patients are made up. *FastAPI, PostgreSQL, React*

[![Clinical note with suggested codes and accept or reject buttons](images/franny-coding.png)](https://github.com/Dolphinator7/franny-clinical-coding)

### Frannie AI

A CRM for small service businesses. AI drafts a reply to each sales enquiry and a person approves it before it's sent. An hourly pipeline is set up to feed the analytics page below, which shows demo data. The code is private for now, and I'm happy to walk you through it. *FastAPI, dbt, Airflow, Next.js*

![Frannie AI analytics page with conversion figures, a weekly chart and a sales funnel](images/frannie-ai.png)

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
| AI | RAG, embeddings, tool calling, output evaluation |
| Data | Airflow, dbt, BigQuery, Snowflake, PostgreSQL |
| Languages | Python, SQL, TypeScript |
| Backend and infrastructure | FastAPI, Docker, Terraform, Google Cloud, GitHub Actions |
