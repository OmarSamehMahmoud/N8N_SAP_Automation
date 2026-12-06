# Setup and Operations Guide

## Scope and safety

This starter implements:
1. Excel upload and extraction for Product Master and BOM.
2. Deterministic required-field checks and duplicate checks for Product Master.
3. Local Ollama review of extracted rows.
4. An approval-ready preview response.
5. A separate SAP OData execution workflow that refuses to run unless `approved=true`, `validation.valid=true`, a non-empty `approver` and supported `kind` are supplied.

**Important:** SAP is still unidentified. OData entity sets, required fields, plant/organization data, material types, BOM usage/alternative, validity dates, CSRF handling, and SAP authorization vary by SAP release and activated service. The execution workflow is a generic scaffold, not a ready-to-run SAP adapter. Do not activate it until SAP IT confirms service metadata and a test system is available.

## Prerequisites

- Existing local n8n instance.
- Ollama installed locally and running.
- A model pulled locally, e.g. `ollama pull qwen2.5:3b`.
- n8n can reach Ollama at `http://127.0.0.1:11434`. If n8n runs in a container, this URL will not point to the host; use the host gateway address and confirm network access.
- SAP OData URL and credentials from SAP Basis/IT before write testing.

## Import

In n8n: **Workflows → Import from File** and import:
- `workflows/01_product_master_intake.json`
- `workflows/02_bom_intake.json`
- `workflows/03_approved_sap_odata_execution.json`

All workflows are inactive after import. Keep them inactive until configured and tested.

## Configure Ollama

Set the n8n process environment variable `OLLAMA_MODEL` (default `qwen2.5:3b`). Confirm Ollama is reachable from the n8n process:
`curl http://127.0.0.1:11434/api/tags`

If n8n is installed as a Windows service, configure environment variables for that service and restart it. If started from PowerShell, set variables before starting n8n, e.g.:
`$env:OLLAMA_MODEL='qwen2.5:3b'; n8n start`

## Excel templates

The repository includes CSV starter templates under `samples/`. Open each CSV in Excel and save it as `.xlsx` before upload. Column names are case-sensitive:
- Product: `Material`, `Description`, `MaterialType`, `BaseUnit`, optional `MaterialGroup`.
- BOM: `ParentMaterial`, `ComponentMaterial`, `Quantity`, `Unit`, optional `ItemNumber`.

The BOM workflow checks that quantity is positive and mandatory columns are present. Add company-specific rules after workshops with Engineering and SAP Master Data teams.

## Test preview

After activating only the relevant preview workflow, upload the Excel file as multipart form-data field named `data`:

Product:
`curl -X POST http://localhost:5678/webhook/sap-ai/products/preview -F "data=@product_master_template.xlsx"`

BOM:
`curl -X POST http://localhost:5678/webhook/sap-ai/bom/preview -F "data=@bom_template.xlsx"`

The response contains normalized records, validation, AI findings and `approvalRequired=true`. This preview does not write to SAP.

## SAP OData configuration

1. Ask SAP Basis/IT to identify exact SAP product/version (ECC or S/4HANA), activated OData service, service root and `$metadata` URL.
2. Confirm exact entity set names and payload properties for material and BOM create operations. Do not assume entity names from this sample.
3. Confirm whether the service supports POST create, PATCH update, batch changes, and what organizational fields are mandatory.
4. Configure n8n HTTP Basic Auth credential named for your SAP test user. In workflow node **SAP OData Create**, select that credential. If your SAP uses OAuth/SAML/client certificates, replace the authentication configuration accordingly.
5. Implement CSRF token fetch/session-cookie handling. SAP Gateway commonly requires a CSRF token for modifying requests; a static token is not a production solution. The sample header is only a placeholder.
6. Set process environment variables from `.env.example`. Do not store passwords or tokens in workflow JSON or Git.
7. Start with SAP sandbox/test client and a dedicated least-privilege technical user.

## Human approval and execution contract

The intake workflow returns a JSON preview. The authorized approver reviews the preview and then sends an approved payload to:
`POST /webhook/sap-ai/execute-approved`

Required body shape:
```json
{
  "approved": true,
  "approver": "employee-id-or-approved-user",
  "kind": "PRODUCT_MASTER",
  "validation": {"valid": true, "errors": []},
  "records": [
    {"Material":"MAT-1000","Description":"Example finished product","MaterialType":"FERT","BaseUnit":"EA"}
  ]
}
```

For BOM use `kind: "BOM"` and records containing the exact SAP payload properties confirmed from `$metadata`.

**Production hardening required:** protect both webhook endpoints with authentication (n8n Header/JWT auth or reverse-proxy SSO), enforce approver authorization server-side, persist immutable approval records, add idempotency keys, implement CSRF/session management, map fields to SAP metadata, add duplicate/existence checks against SAP, and handle partial failures/retries safely. Do not expose the execution webhook publicly.

## Troubleshooting

- `ECONNREFUSED 127.0.0.1:11434`: Ollama is not running or n8n is isolated in a container.
- Excel extraction fails: verify `.xlsx`, multipart field `data`, and exact template headers.
- AI returns invalid JSON: use a supported Ollama model and check `/api/chat`; the workflow keeps a parse-error diagnostic in the preview.
- SAP 401/403: check credential, user authorization, client, and SAP gateway policy.
- SAP 403 CSRF: implement token fetch with session cookie and send the returned token.
- SAP 404: verify service root and entity set using `$metadata`.
- SAP validation error: use SAP response details and adjust mapping; never blindly retry create requests.

## Next implementation phase

Once SAP release and service metadata are confirmed, implement typed Product and BOM mappings, SAP read-before-write checks, CSRF token/session handling, approval persistence, audit database, and update semantics (PATCH/ETag) for the exact SAP service.
