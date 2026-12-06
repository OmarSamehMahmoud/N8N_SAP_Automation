# SAP AI Operations Hub

Local-first n8n automation for SAP Product Master and BOM operations, using Excel intake, Ollama AI assistance, validation, and human approval.

See `docs/` for setup and `workflows/` for importable n8n workflows. Configure SAP OData details before enabling write operations.


## Starter package

Download the importable starter bundle from the project conversation artifact `SAP_AI_Operations_Hub.zip`. It contains three inactive n8n workflows (Product Master intake, BOM intake, and gated SAP OData execution), Excel templates, environment-variable template, and setup documentation.

## Important integration boundary

The SAP system/version and OData metadata have not yet been identified. The execution workflow is a generic scaffold and must remain inactive until SAP IT confirms the service root, `$metadata`, entity sets, payload fields, CSRF/session requirements, and test credentials. Intake workflows only generate a preview; they do not write to SAP.
