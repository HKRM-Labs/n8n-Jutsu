# 🌸 SenbonFlows — Open-Source n8n Workflow Template Archive

> *Inspired by **Senbonzakura** (千本桜 — "A Thousand Petals"): 17,188 production-ready, deduplicated n8n automation blueprints organized in one place by **HKRM-Labs**.*

![Workflows](https://img.shields.io/badge/Workflows-17,188-ff6d5a?style=for-the-badge) ![Categories](https://img.shields.io/badge/Categories-11-4ecdc4?style=for-the-badge) ![Subcategories](https://img.shields.io/badge/Subcategories-47-3b82f6?style=for-the-badge) ![Code--Free](https://img.shields.io/badge/Templates_Only-No_Code-10b981?style=for-the-badge)

## Why SenbonFlows?
- **Templates Only — Zero Bloat:** No application code, servers, or scripts — strictly clean, downloadable `.json` n8n workflows and folder `README.md` guides.
- **No Play / Toy / Broken Flows:** Every workflow is schema-verified, wired with valid node connections, and filtered to remove trivial 1–2 node tests, stubs, and demo experiments.
- **Deduplicated & Sanitized:** Consolidated from 19 open-source n8n repositories (52,851 raw JSONs → **17,188** unique workflows) with credential IDs normalized and accidental tokens scrubbed.
- **Every Folder Documented:** Every category and subcategory folder contains its own `README.md` listing every template, trigger type, integrations, node count, and direct download link.

---

## Categories & Subcategories

| # | Category | Focus | Templates |
|---|---|---|---:|
| 01 | [AI & Autonomous Agents](./01-ai-and-agents/README.md) | Autonomous AI agents, RAG pipelines, document AI, voice/audio, vision, and structured LLM workflows. | **1,723** |
| 02 | [Marketing & Content Creation](./02-marketing-and-content/README.md) | SEO blogging, social media publishing, content repurposing, email campaigns, and ad analytics. | **2,433** |
| 03 | [Sales & CRM Automation](./03-sales-and-crm/README.md) | Lead capture, contact enrichment, CRM synchronization, outreach sequences, and meeting intelligence. | **2,048** |
| 04 | [Customer Support & Messaging Bots](./04-customer-support-and-bots/README.md) | AI support chatbots, WhatsApp/Telegram bots, helpdesk ticketing, and customer feedback pipelines. | **2,279** |
| 05 | [Finance, Accounting & Trading](./05-finance-and-accounting/README.md) | Invoicing, receipt OCR, payment webhooks, accounting ledger sync, and financial/crypto alerting. | **1,494** |
| 06 | [E-Commerce & Retail Operations](./06-ecommerce-and-retail/README.md) | Storefront automation, order fulfillment, inventory synchronization, and customer lifecycle workflows. | **548** |
| 07 | [DevOps, Security & Engineering](./07-devops-and-engineering/README.md) | GitHub/CI-CD automation, uptime/security monitoring, backups, database ETL, and API orchestration. | **2,911** |
| 08 | [Productivity & Workspace Ops](./08-productivity-and-workspace/README.md) | Email triage, calendar scheduling, Notion/Airtable knowledge bases, Slack/Discord ops, and cloud storage. | **1,512** |
| 09 | [Data Scraping & Market Research](./09-data-scraping-and-research/README.md) | Web scraping, RSS/news aggregation, spreadsheet pipelines, and competitive intelligence. | **888** |
| 10 | [HR & Business Operations](./10-hr-and-operations/README.md) | Recruiting, resume screening, employee onboarding, approvals, and internal compliance. | **702** |
| 11 | [Industry Vertical Workflows](./11-industry-verticals/README.md) | Specialized production workflows for real estate, legal, and healthcare/education. | **650** |

### Top Integrations Covered
HTTP Request (7,932), Google Sheets (5,034), OpenAI (4,714), AI Agent (3,832), Gmail (3,277), Webhook (3,270), Slack (2,562), Telegram (1,715), Form (1,571), Google Gemini (1,450), Google Drive (1,448), LLM Chain (1,241)

---

## How to Import a Template into n8n
1. Browse any category folder above and open its `README.md` to pick a workflow.
2. Click the `.json` link in the **Download** column and save/copy the raw JSON.
3. In your n8n instance: create a new workflow → click **`...` (Menu)** → **Import from File** (or paste JSON directly onto the canvas).
4. Connect your own API/OAuth credentials in the highlighted nodes and activate.

## Attribution & License
- See [SOURCES.md](./SOURCES.md) for the full list of upstream open-source repositories and deduplication metrics.
- See [LICENSE](./LICENSE) for repository licensing.
