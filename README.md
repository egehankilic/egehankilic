<a href="https://www.egehankilic.com/"><img src="assets/egehan-koby-header-v4.png" alt="Egehan Kılıç — Applied AI engineering. Software developer at snacc-it. Co-founder of Koby." width="100%"></a>

Software developer at [snacc-it](https://www.snacc-it.de) and co-founder & CTO of Koby.
I build LLM agents and retrieval systems where deterministic code verifies what the model
says, backed by automated tests and CI/CD quality gates. B.Sc. Computer Science at
FH Aachen (GPA 1.3, e-fellows.net scholar, selected as AI Pioneer 2026).

[Website](https://www.egehankilic.com) · [LinkedIn](https://www.linkedin.com/in/egehankilic/) · egehanantalya@gmail.com

## Current work

### Koby · co-founder & CTO

Private repo, TypeScript. An AI pipeline that reads a small business's public data and
returns at most three priorities, each tied to evidence. I architected the AI core and the
cost controls and lead both. Closed beta.

- CI-gated releases every day, protected by about 2,600 automated test cases in 240 files and
  7 GitHub Actions workflows (lint, type checks, tests, build, PostgreSQL 16 migration check)
- A merge-guard bot I built that blocks secrets, `.env` files and destructive SQL, and holds
  pull requests from cloud agents until a person approves them
- Tokens per analysis cut by 55 to 62% on three real businesses by trimming payloads, removing
  duplicate requests and caching image results. A repeat analysis with unchanged images costs
  $0.05 to $0.06
- Median load time of the customer report cut from 566 to 209 ms
- 12 external APIs, including OpenAI, Google Places, Google Ads, GA4, Meta and TikTok, with
  per-minute and daily limits on model calls
- Runs on AWS Lightsail with no open web port: traffic comes in through a Cloudflare Tunnel,
  and the app verifies the signed Cloudflare Access token itself
- We develop with coding agents: Claude Code runs Claude Sonnet 5.5 and Opus 5.5 through
  AWS Bedrock

[Case study](https://www.egehankilic.com/projects/koby)

### ETHICA at snacc-it · software developer (AI)

ETHICA is a €5.79M CELTIC-NEXT research project on digital product passports, with
Fraunhofer IML and FH Aachen among the partners. I own snacc-it's AI engineering track.

- Built the Compliance Expert prototype: an LLM agent with four tools and BM25 search over
  812 passages of EU law. Every quote is verified in deterministic code, and 21 tests pass
- Present technical demos to the consortium partners
- Moving the service from TypeScript to Python

## Public code

| Project | What it shows |
| --- | --- |
| [DeepScholar](https://github.com/egehankilic/deepscholar) | Python, FastAPI and PostgreSQL with pgvector. Hybrid search, BM25 reranking and answers linked to their source passages. Runs locally with Ollama. |
| [RFM Customer Segmentation](https://github.com/egehankilic/rfm-customer-segmentation) | Python, pandas and scikit-learn. 397,884 transactions, 4,338 customers, five K-means clusters (silhouette 0.617). Team project. |
| [Mars Rover (ROS 2)](https://github.com/egehankilic/jpl-mars-rover) | C code generated from an AutoFOCUS 3 model, ROS 2 nodes in C++, simulation in Gazebo. Team project. |
| [Bank Application](https://github.com/egehankilic/Bank_Application) | Java and JavaFX with 33 JUnit tests. |

## Tools

- **Languages:** Python, TypeScript, C++, Java, SQL
- **AI & Retrieval:** OpenAI API, AWS Bedrock, LLM agents, RAG, Ollama, pgvector, BM25, scikit-learn
- **Backend, Cloud & Delivery:** FastAPI, Next.js, PostgreSQL, Prisma, Docker, AWS (Lightsail, Bedrock), Cloudflare (Tunnel, Access), GitHub Actions, pytest, JUnit

Languages: German (C1 — telc C1 Hochschule), English (C1), Turkish (native).
