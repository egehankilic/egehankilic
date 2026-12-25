# Egehan Kılıç

Software developer at [snacc-it](https://www.snacc-it.de) and co-founder of Koby.
I build LLM agents and retrieval systems that have to show their evidence, and the
tests and CI/CD around them. I study computer science at FH Aachen (GPA 1.3).

[Website](https://www.egehankilic.com) · [LinkedIn](https://www.linkedin.com/in/egehankilic/) · egehanantalya@gmail.com

## Current work

### Koby · co-founder

Private repo, TypeScript. An AI pipeline that reads a small business's public data and
returns at most three priorities, each tied to evidence. I architected the AI core and the
cost controls and lead both.

- 375 merged pull requests in 34 days (22 November to 25 December 2026), 193 of them under
  my name, many written with coding agents
- About 2,600 test cases in 240 files, and 7 GitHub Actions workflows. CI runs lint, type
  checks, tests, a build and a PostgreSQL 16 migration check
- A merge bot I built that blocks secrets, `.env` files and destructive SQL, and holds pull
  requests from cloud agents until a person approves them
- 12 outside services connected, including OpenAI, Google Places, Google Ads, GA4, Meta
  and TikTok
- Tokens per analysis cut by 55 to 62% on three real businesses. A repeat analysis with
  unchanged images costs $0.05 to $0.06

[Case study](https://www.egehankilic.com/projects/koby)

### ETHICA at snacc-it · software developer

Private repo, TypeScript. ETHICA is a €5.79M CELTIC-NEXT research project on digital
product passports, with Fraunhofer IML and FH Aachen among the partners. I built its
Compliance Expert prototype: an LLM agent with four tools and BM25 search over 812 passages
of EU law. Every quote is verified in deterministic code, and 21 tests pass.

## Public code

| Project | What it shows |
| --- | --- |
| [DeepScholar](https://github.com/egehankilic/deepscholar) | Python, FastAPI and PostgreSQL with pgvector. Hybrid search, BM25 reranking and answers linked to their source passages. Runs locally with Ollama. |
| [RFM Customer Segmentation](https://github.com/egehankilic/rfm-customer-segmentation) | Python, pandas and scikit-learn. 397,884 transactions, 4,338 customers, five K-means clusters. Team project. |
| [Mars Rover (ROS 2)](https://github.com/egehankilic/jpl-mars-rover) | C code generated from an AutoFOCUS 3 model, ROS 2 nodes in C++, simulation in Gazebo. Team project. |
| [Bank Application](https://github.com/egehankilic/Bank_Application) | Java and JavaFX with 33 JUnit tests. |

## Tools

Python, TypeScript, C++, Java and SQL. FastAPI, Next.js, PostgreSQL, Prisma and Docker.
OpenAI API, Ollama, pgvector and scikit-learn. pytest, JUnit, GitHub Actions and AWS Lightsail.

I work in German, English and Turkish.
