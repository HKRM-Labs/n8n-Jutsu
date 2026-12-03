# Upstream Open-Source Sources & Extraction Audit

Every workflow in **SenbonFlows** was extracted one-by-one from public open-source n8n template repositories, validated for complete JSON node/edge structure, scrubbed of accidental secrets/PII, filtered to remove trivial play/experiment stubs, and deduplicated across repositories.

## Extraction Summary
- **Total Raw JSON Files Inspected:** 52,851
- **Duplicates Collapsed Across Repositories:** 33,504
- **Play / Stub / Broken Workflows Removed:** 2,159
- **Secrets / Tokens Scrubbed:** 279
- **Final Verified Production Workflows:** **17,188**

## Source Repositories

| Repository | Raw JSONs | Final Primary Attribution |
|---|---:|---:|
| [DTiapan/ai-agents-handbook](https://github.com/DTiapan/ai-agents-handbook) | 1 | 1 |
| [Danitilahun/n8n-workflow-templates](https://github.com/Danitilahun/n8n-workflow-templates) | 2,053 | 0 |
| [DragonJAR/n8n-workflows-esp](https://github.com/DragonJAR/n8n-workflows-esp) | 10,405 | 54 |
| [Marvomatic/n8n-templates](https://github.com/Marvomatic/n8n-templates) | 21 | 20 |
| [Sayerxofficial/n8n](https://github.com/Sayerxofficial/n8n) | 2,053 | 0 |
| [ScraperNode/awesome-n8n-templates](https://github.com/ScraperNode/awesome-n8n-templates) | 13,593 | 12,668 |
| [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows) | 2,072 | 1,288 |
| [djeknet/n8n-master-workflows](https://github.com/djeknet/n8n-master-workflows) | 5,024 | 7 |
| [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) | 369 | 352 |
| [felix-sattler-easybits/n8n-workflows](https://github.com/felix-sattler-easybits/n8n-workflows) | 37 | 15 |
| [lucaswalter/n8n-ai-automations](https://github.com/lucaswalter/n8n-ai-automations) | 38 | 28 |
| [nusquama/n8nworkflows.xyz](https://github.com/nusquama/n8nworkflows.xyz) | 10,439 | 549 |
| [ritik-prog/n8n-automation-templates-5000](https://github.com/ritik-prog/n8n-automation-templates-5000) | 6,259 | 2,167 |
| [scholarpeak/n8n-workflows](https://github.com/scholarpeak/n8n-workflows) | 285 | 1 |
| [wassupjay/n8n-free-templates](https://github.com/wassupjay/n8n-free-templates) | 202 | 49 |
