# SAP AI Operations Hub

Local-first n8n starter for SAP Product Master and BOM operations using Excel intake, local Ollama AI review, deterministic validation, human approval, and SAP OData execution scaffolding.

## Repository contents

- `workflows/01_product_master_intake.json` — Product Master Excel intake, validation, and local AI review.
- `workflows/02_bom_intake.json` — BOM Excel intake, validation, and local AI review.
- `workflows/SAP_AI_Operations_Hub_All_In_One.json` — **all three processes combined into one n8n canvas** (20 nodes, three independent webhook entry points).
- `workflows/03_approved_sap_odata_execution.json` — standalone SAP write workflow with an explicit approval gate.
- `samples/` — CSV starter templates for Product Master and BOM.
- `config/.env.example` — environment variable template.
- `docs/SETUP_AND_OPERATIONS.md` — installation, import, testing, SAP configuration, and safety notes.

## Quick start

1. Install and start local n8n.
2. Install Ollama and pull a lightweight model:
   `ollama pull qwen2.5:3b`
3. Import the three JSON files from `workflows/` using **Workflows → Import from File**.
4. Open the CSV templates in Excel and save them as `.xlsx` files before upload.
5. Configure the n8n process environment and test the preview workflows first.

See [Setup and Operations](docs/SETUP_AND_OPERATIONS.md) for complete instructions.

## Important SAP integration boundary

**The SAP system/version and OData metadata have not yet been identified.** The execution workflow is a generic scaffold, not a production-ready SAP adapter. Keep it inactive until SAP IT confirms the service root, `$metadata`, entity sets, payload fields, authentication, CSRF/session requirements, and test credentials.

The intake workflows only generate previews; they do not write to SAP. The execution workflow requires an approved payload, but production deployment still needs authenticated webhooks, server-side approver authorization, persistent audit/approval records, idempotency, correct CSRF/session handling, and SAP-specific field mapping.

Never commit SAP passwords, tokens, or other secrets.
