# Contributing to n8n-Jutsu

Contributions of clean, production-ready n8n workflow templates are welcome. Because this repository stores **templates and documentation only (no code)**, every pull request must follow the rules below.

## 1. Template Requirements
- **Valid n8n JSON:** Must be valid UTF-8 JSON containing non-empty `nodes` and `connections`.
- **Production-Usable (No Play/Test Stubs):** Workflows must have **at least 3 meaningful operational nodes** (excluding `stickyNote`, `noOp`, `stopAndError`) and wired connections. Do not submit hello-world demos, unfinished tests, or generic `My workflow` stubs.
- **No Application Code:** Do not add scripts, apps, packages, or binaries.

## 2. Required Sanitization Before Committing
Before opening a PR, scrub all personal or environment-specific data from your `.json` file:
- Set `"active": false` and `"pinData": {}`
- Remove top-level `"id"`, `"versionId"`, `"meta.instanceId"`, and node `"webhookId"` fields
- Clear credential `"id"` strings (`"id": ""`) while keeping descriptive credential `"name"` labels
- Replace all API keys, bearer tokens, private webhook URLs, Google Sheet IDs, personal emails, and phone numbers with clear placeholders (e.g., `YOUR_API_KEY`, `YOUR_GOOGLE_SHEET_ID`)

## 3. File Placement & Naming
- Place your workflow inside the best-matching `<category>/<subcategory>/` folder (see [README.md](./README.md) for the 11 categories).
- Use lowercase `kebab-case` for the filename (e.g., `internship-mail-sender.json`).

## 4. Update Documentation (`README.md`)
1. Add a row (in alphabetical order) to the target subcategory's `README.md` table:
   ```markdown
   | **Workflow Title** | Concise 1-sentence summary of what it does. | Form / Webhook / Schedule | Google Sheets, Gmail | [your-workflow.json](./your-workflow.json) |
   ```
2. Update the workflow count in:
   - The subcategory `README.md`
   - The parent category `README.md`
   - The root [README.md](./README.md)

## 5. Pull Request Checklist
- [ ] File is placed in the correct `<category>/<subcategory>/` folder with a `kebab-case.json` filename
- [ ] JSON parses cleanly and contains no secrets, credential IDs, or personal data
- [ ] Subcategory, category, and root `README.md` files are updated with accurate links and counts
- [ ] Open a pull request against `main` with a clear title (e.g., `feat(hr): add <workflow-name> template`)
