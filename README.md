<h1 align="center">Hi, I'm Lucas 👋</h1>
<h3 align="center">Back-end Engineer · C# / .NET · Python</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasalves-backend"><img src="https://img.shields.io/badge/LinkedIn-lucasalves--backend-0A66C2?logo=linkedin&logoColor=white" /></a>
  <a href="mailto:luuucasdev@gmail.com"><img src="https://img.shields.io/badge/Email-luuucasdev%40gmail.com-EA4335?logo=gmail&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Location-São_Paulo,_Brazil-2EA44F?logo=googlemaps&logoColor=white" />
</p>

I build back-end systems: APIs, messaging, background processing and the integrations that keep them reliable. About four years in software engineering, working with **C#/.NET** and **Python** on systems that handle real money and real traffic.

Lately I've been focused on **putting AI to work inside back-end systems**: agents that call typed tools, retrieval over company documents, and LLM features that are evaluated, observable and safe by design.

### 🧰 Stack

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)

### 💼 Experience

**Back-end Developer** · Better Now Tecnologia, allocated to Alelo · *Oct 2024 – present*
- Background jobs in C#/.NET for an internal Test Data Management platform: generating and validating test data and bank files for payment systems.
- CNAB file processing, Oracle databases, payment APIs and RabbitMQ messaging.

**Software Engineer** · Pagare Instituição de Pagamentos · *Oct 2022 – Oct 2024*
- Production payment systems processing thousands of transactions a month: **PIX, credit cards and boletos**.
- Built a **cashback feature in "coins"** for a large client's cards, redeemable at major partner retailers.

**IT Support Analyst** · Hospital das Clínicas da FMUSP · *May 2021 – Oct 2022*

### 🎓 Education

- **Postgraduate in .NET Software Architecture** · *in progress*
- **FIAP**
- **ETEC** · Technical Qualification in IT

### 🚀 Featured projects

| Project | What it does | Highlights |
|---|---|---|
| 🧠 [**CompanyBrain**](https://github.com/LuuucasDev/CompanyBrain) | AI analyst that investigates sales, support and documents to explain *why* numbers changed | Tool-calling agent · weekly insights job · **MCP server** |
| 📚 [**DocMind**](https://github.com/LuuucasDev/DocMind) | Q&A over company documents with verified citations | Hybrid search (pgvector + BM25, RRF) · grounding check · **evals in CI** |
| 🛡️ [**FraudShield**](https://github.com/LuuucasDev/FraudShield) | Tiered fraud detection: rules → Claude → human review | Transactional outbox · RabbitMQ + DLQ · idempotent API |
| 🏦 [**BankCore**](https://github.com/LuuucasDev/BankCore) | Multi-tenant core banking API with an AI assistant | Double-entry ledger · holds · read-only scoped AI tools · MCP |
| 🤖 [**ReviewPilot**](https://github.com/LuuucasDev/ReviewPilot) | AI code reviewer for GitHub pull requests | Signed webhooks · diff line mapping · background worker |
| 🧾 [**InvoiceLens**](https://github.com/LuuucasDev/InvoiceLens) | Reads invoices from PDFs/photos and verifies every number | Claude vision · deterministic validation · review queue |
| 🎫 [**TicketTriage**](https://github.com/LuuucasDev/TicketTriage) | Support triage: classify, prioritise, draft replies, route | PII redaction before the LLM · guardrails · eval gate |
| 🧾 [**CnabInsight**](https://github.com/LuuucasDev/CnabInsight) | Validates CNAB 240/400 bank files and explains errors | Declarative layouts · 20+ rules · LGPD-aware masking |

All projects run on **.NET 10 (LTS)**, ship with **automated tests, Docker and GitHub Actions**, and include an **offline demo mode**: you can clone and run them without any API key.

### 💡 How I approach AI features

- **Deterministic where it matters.** Validation, money and permissions live in code. The model reads, reasons and explains.
- **Typed, auditable outputs.** Structured output instead of string parsing, and every tool call returned with the answer.
- **Measured, not guessed.** Eval datasets and CI quality gates for retrieval and classification.
- **Safe by default.** PII redacted before prompts, read-only tools, fail-safe to human review.
