# Inventory Cover Reporting Engine

## Purpose

This project is a local Python reporting engine for Amazon Vendor Central inventory-cover workflows.

It converts source exports and trackers into validated backend artifacts, then produces a final inventory-cover report for operating review. Pipelines 1, 2, and 3 are independent ingestion pipelines. Pipeline 4 consumes their stable latest backend outputs through sheet and column contracts; it does not depend on the internal file-reading logic of the source pipelines and does not mutate source artifacts.

## System Overview

```text
Amazon PO Items exports
        │
        ▼
Pipeline 1 — PO Items Consolidation
        │
        ├── latest backend: PO_Items_Backend_Audit_latest.xlsx / PO_Items_Master
        │
B2B Dispatch Tracker Excel or Google Sheets
        │
        ▼
Pipeline 2 — B2B Dispatch Tracker
        │
        ├── latest backend: B2B_Dispatch_Backend_Audit_latest.xlsx / B2B_Dispatch_Master
        │
Amazon Vendor Central Sales export + Inventory export
        │
        ▼
Pipeline 3 — Sales & Inventory Backend
        │
        ├── latest backend: Sales_Backend_Audit_latest.xlsx / Sales_Master
        └── latest backend: Inventory_Backend_Audit_latest.xlsx / Inventory_Master

Pipeline 4 — Inventory Cover Calculation Engine
        │
        ├── Inventory_Cover_Report_latest.xlsx
        └── Inventory_Cover_Backend_Audit_latest.xlsx

Optional layers:
        ├── SMTP email delivery
        ├── Google Drive latest-report upload
        └── Streamlit read-only dashboard
```

Pipeline 4 is the calculation boundary. Email, Google Drive, and Streamlit are delivery or consumption layers and do not change calculation logic.

## Repository Layout

```text
src/inventory_cover/        Python package: configuration, IO, normalization, pipelines, reports, validation.
scripts/                    Thin script wrappers for running pipelines from a checkout.
tests/                      Pytest suite using synthetic fixtures.
data/incoming/              Local raw input folders. Ignored by Git.
data/reference/             Local reference workbooks. Ignored by Git.
data/processed/             Latest processed artifacts. Ignored by Git.
runs/                       Timestamped run folders with copied inputs, outputs, logs, metadata, and validation files.
secrets/                    Local Google credentials and tokens. Ignored by Git.
.streamlit/                 Local Streamlit secrets template and private dashboard secrets.
streamlit_app.py            Read-only dashboard entrypoint.
pyproject.toml              Package metadata, dependencies, and CLI entrypoint.
```

## Pipelines

### Pipeline 1 — PO Items Consolidation

**Purpose**

Consolidates multiple Amazon PO Items Excel exports into one normalized PO backend and one simplified team workbook.

**Inputs**

```text
data/incoming/po_items/
```

Default file policy:

```text
Minimum files: 2
Maximum files: 10
Allowed file type: .xlsx
Ignored files: temporary Excel files beginning with ~$
```

Use `--allow-single-file` only for an intentional one-file run. Use `--allow-more-than-max-files` only after confirming the input folder is correct.

**Processing responsibility**

- Discovers PO Items workbooks.
- Copies raw inputs into the run folder.
- Detects and normalizes PO item rows.
- Preserves source file, sheet, and source-row traceability.
- Flags duplicate business rows.
- Optionally drops exact duplicate rows with `--dedupe-exact-rows`.

**Outputs**

```text
runs/<RUN_ID>/outputs/po_items/PO_Items_Team_Workbook_<RUN_ID>.xlsx
runs/<RUN_ID>/outputs/po_items/PO_Items_Backend_Audit_<RUN_ID>.xlsx

data/processed/po_items/latest/PO_Items_Team_Workbook_latest.xlsx
data/processed/po_items/latest/PO_Items_Backend_Audit_latest.xlsx
```

Team workbook sheets:

```text
PO_Items
Column_Guide
```

Backend audit workbook sheets:

```text
PO_Items_Master
Run_Summary
File_Audit
Validation_Issues
Duplicates
```

**Main commands**

```bash
python -m inventory_cover.cli run-po-items --input-dir data/incoming/po_items
python scripts/run_po_items_pipeline.py --input-dir data/incoming/po_items
```

### Pipeline 2 — B2B Dispatch Tracker

**Purpose**

Builds the B2B dispatch backend used by Pipeline 4 as own in-transit quantity.

**Inputs**

Local Excel mode:

```text
data/incoming/b2b_dispatch/
```

Google Sheets mode:

```text
Configured spreadsheet tabs:
RK PO 007GK
CLICKTECK DISPATCH 
ETRADE DISPATCH 
```

The source spelling `CLICKTECK` is intentional. The reader also tolerates `CLICKTECH` through normalized title matching.

**Processing responsibility**

- Reads the B2B Dispatch Tracker from local Excel or Google Sheets.
- Extracts RK, Clicktech, and Etrade dispatch sheets only.
- Filters rows by an inclusive dispatch-date window.
- Preserves actual source tab names in audit output.
- Writes a backend-only workbook; no team workbook is produced.
- Treats no rows in the lookback window as a warning and writes an empty latest backend workbook for downstream zero-transit behavior.

**Outputs**

```text
runs/<RUN_ID>/outputs/b2b_dispatch/B2B_Dispatch_Backend_Audit_<RUN_ID>.xlsx
data/processed/b2b_dispatch/latest/B2B_Dispatch_Backend_Audit_latest.xlsx
```

Backend audit workbook sheets:

```text
B2B_Dispatch_Master
Run_Summary
Sheet_Audit
Validation_Issues
Duplicates
```

**Main commands**

Local Excel mode:

```bash
python -m inventory_cover.cli run-b2b-dispatch --input-dir data/incoming/b2b_dispatch
python scripts/run_b2b_dispatch_pipeline.py --input-dir data/incoming/b2b_dispatch
```

Google Sheets mode:

```bash
python -m inventory_cover.cli run-b2b-dispatch \
  --source google-sheets \
  --google-spreadsheet-id <google-spreadsheet-id> \
  --b2b-as-of-date 2026-06-30 \
  --b2b-lookback-days 2
```

```bash
python scripts/run_b2b_dispatch_pipeline.py \
  --source google-sheets \
  --google-spreadsheet-id <google-spreadsheet-id>
```

**Validation and traceability**

- Local Excel mode fails if no `.xlsx` file is found.
- Local Excel mode fails on multiple files unless `--allow-multiple-files` is used.
- Target sheet validation fails if no RK, Clicktech, or Etrade target sheet is found.
- Missing target sheets are errors by default and warnings only with `--allow-missing-target-sheets`.
- The date window is inclusive. For example, `--b2b-as-of-date 2026-06-30 --b2b-lookback-days 2` includes 2026-06-28 through 2026-06-30.

### Pipeline 3 — Sales & Inventory Backend

**Purpose**

Normalizes Amazon Vendor Central Sales and Inventory exports into backend artifacts consumed by Pipeline 4.

**Inputs**

```text
data/incoming/sales/
data/incoming/inventory/
data/reference/sales_inventory_mapping/
```

The mapping folder is optional. If exactly one `.xlsx` workbook is present, Pipeline 3 uses it as an ASIN/SKU reference for blank identifiers only. Expected mapping columns are:

```text
ASIN
SKU
Master SKU        optional
```

**Processing responsibility**

- Discovers sales and inventory workbooks independently.
- Supports sales-only or inventory-only runs by default.
- Fails when both sales and inventory inputs are missing.
- Fails on multiple sales or inventory files unless the matching allow-multiple flag is used.
- Scans the first 20 rows to detect headers.
- Preserves key identifiers as text.
- Enriches blank ASIN or Model Number from unique mapping matches.
- Warns for missing optional columns and unknown extra source columns.
- Audits duplicates and keeps them by default.
- Drops only exact normalized duplicate rows when `--dedupe-exact-rows` is enabled.

**Outputs**

```text
runs/<RUN_ID>/outputs/sales_inventory/Sales_Backend_Audit_<RUN_ID>.xlsx
runs/<RUN_ID>/outputs/sales_inventory/Inventory_Backend_Audit_<RUN_ID>.xlsx
runs/<RUN_ID>/outputs/sales_inventory/Sales_Inventory_Run_Summary_<RUN_ID>.xlsx

data/processed/sales_inventory/latest/Sales_Backend_Audit_latest.xlsx
data/processed/sales_inventory/latest/Inventory_Backend_Audit_latest.xlsx
data/processed/sales_inventory/latest/Sales_Inventory_Run_Summary_latest.xlsx
```

Sales backend workbook sheets:

```text
Sales_Master
Run_Summary
File_Audit
Validation_Issues
Duplicates
Mapping_Audit
Processing_Guide
```

Inventory backend workbook sheets:

```text
Inventory_Master
Run_Summary
File_Audit
Validation_Issues
Duplicates
Mapping_Audit
Processing_Guide
```

Combined run summary workbook sheets:

```text
Run_Summary
Source_Status
Validation_Issues
Mapping_Audit
Processing_Guide
```

**Main commands**

```bash
python -m inventory_cover.cli run-sales-inventory \
  --sales-input-dir data/incoming/sales \
  --inventory-input-dir data/incoming/inventory \
  --mapping-input-dir data/reference/sales_inventory_mapping
```

```bash
python scripts/run_sales_inventory_pipeline.py \
  --sales-input-dir data/incoming/sales \
  --inventory-input-dir data/incoming/inventory \
  --mapping-input-dir data/reference/sales_inventory_mapping
```

Useful options:

```bash
python scripts/run_sales_inventory_pipeline.py --require-sales
python scripts/run_sales_inventory_pipeline.py --require-inventory
python scripts/run_sales_inventory_pipeline.py --allow-multiple-sales-files
python scripts/run_sales_inventory_pipeline.py --allow-multiple-inventory-files
python scripts/run_sales_inventory_pipeline.py --dedupe-exact-rows
python scripts/run_sales_inventory_pipeline.py --log-level DEBUG
```

### Pipeline 4 — Inventory Cover Calculation Engine

**Purpose**

Builds the final product-level inventory-cover report from the latest backend outputs of Pipelines 1, 2, and 3.

**Inputs**

Pipeline 4 consumes these latest artifacts:

```text
data/processed/po_items/latest/PO_Items_Backend_Audit_latest.xlsx        sheet: PO_Items_Master
data/processed/b2b_dispatch/latest/B2B_Dispatch_Backend_Audit_latest.xlsx sheet: B2B_Dispatch_Master
data/processed/sales_inventory/latest/Sales_Backend_Audit_latest.xlsx     sheet: Sales_Master
data/processed/sales_inventory/latest/Inventory_Backend_Audit_latest.xlsx sheet: Inventory_Master
```

Optional reference:

```text
data/reference/master_data/ASIN_Master.xlsx                              sheet: ASIN_Master
```

If the ASIN master is absent or a product has no aligned target, the engine uses the configured default target DOH.

**Processing responsibility**

- Copies the exact backend workbooks consumed into `runs/<RUN_ID>/inputs/inventory_cover/`.
- Builds a product universe keyed by ASIN, falling back to Model Number / SKU.
- Aggregates sales units, sellable on-hand units, Amazon in-transit units, own in-transit units, and open PO quantity.
- Applies ASIN master enrichment when available.
- Calculates DRR, DOH, DOC, Target DOH, Gap to Target Units, Cover Bucket, and Cover Alert.
- Writes a visible team workbook with formulas and cached calculated values.
- Writes a backend audit workbook with source-row traceability, source summaries, validation issues, calculation audit, and run metadata.

**Outputs**

```text
runs/<RUN_ID>/outputs/inventory_cover/Inventory_Cover_Report_<RUN_ID>.xlsx
runs/<RUN_ID>/outputs/inventory_cover/Inventory_Cover_Backend_Audit_<RUN_ID>.xlsx

data/processed/inventory_cover/latest/Inventory_Cover_Report_latest.xlsx
data/processed/inventory_cover/latest/Inventory_Cover_Backend_Audit_latest.xlsx
```

Team workbook sheets:

```text
Inventory_Cover_Report
Formula_Audit        hidden by default
Critical
High_Risk
Watch
Near_Target
Healthy
No_Sales
Formula_Guide
Source_Summary
```

Backend audit workbook sheets:

```text
Inventory_Cover_Master
Source_Row_Trace
Source_Summary
Validation_Issues
Calculation_Audit
Formula_Guide
Run_Metadata
```

**Main commands**

```bash
python -m inventory_cover.cli run-inventory-cover
python scripts/run_inventory_cover_pipeline.py
```

Useful options:

```bash
python -m inventory_cover.cli run-inventory-cover --sales-window-days 30
python -m inventory_cover.cli run-inventory-cover --default-target-doh 30
python -m inventory_cover.cli run-inventory-cover --asin-master-path data/reference/master_data/ASIN_Master.xlsx
python -m inventory_cover.cli run-inventory-cover --strict-freshness
python -m inventory_cover.cli run-inventory-cover --blank-numeric-policy zero_for_calculation
```

## Inventory Cover Logic

Pipeline 4 calculates the following report fields:

| Field | Logic |
| --- | --- |
| Sales Days | Computed from the latest Sales source period and capped to the configured sales window. |
| Daily Run Rate (DRR) | `Sales Units / Sales Days`. |
| DOH | `(Sellable On Hand Units + Amazon In-Transit Units) / DRR`. |
| DOC | `(Sellable On Hand Units + Amazon In-Transit Units + Own In-Transit Units + Open PO Quantity) / DRR`. |
| Target DOH | Aligned DOH Target when available; otherwise the configured default target. |
| Gap to Target Units | `MAX(Target DOH * DRR - total supply units, 0)`. |
| Cover Bucket | Bucket assigned from DOC. |
| Cover Alert | Operational alert text assigned from Cover Bucket. |

The formula cells are divide-by-zero safe. When DRR is zero, DOH and DOC show `No Sales`.

Cover bucket thresholds:

```text
DOC < 5          Critical       Immediate action
5 <= DOC < 15    High Risk      Urgent replenishment
15 <= DOC < 25   Watch          Plan replenishment
25 <= DOC <= 30  Near Target    Monitor
DOC > 30         Healthy        No immediate action
No DRR           No Sales       No sales in selected period
```

Blank numeric policy:

```text
Sales Units
Sellable On Hand Units
Amazon In-Transit Units
Own In-Transit Units
Open PO Quantity
```

Blank values in these columns are treated as zero for calculation only. Raw source values remain preserved in the source backend workbooks and are traceable in the backend audit workbook.

Products with no sales row still retain the latest selected sales period in backend/audit context when a sales source exists. They remain classified as `No Sales` because DRR is zero.

## Running the System

### Install

```bash
python -m pip install -e .
```

Development install:

```bash
python -m pip install -e ".[dev]"
```

### Test

```bash
python -m pytest
```

### List CLI commands

```bash
python -m inventory_cover.cli list-pipelines
```

### Run source pipelines only

Sequential:

```bash
python -m inventory_cover.cli run-source-pipelines
python scripts/run_source_pipelines.py
```

Parallel:

```bash
python -m inventory_cover.cli run-source-pipelines --parallel
python scripts/run_source_pipelines.py --parallel
```

Parallel mode isolates run folders under:

```text
runs/source_pipelines/po_items/
runs/source_pipelines/b2b_dispatch/
runs/source_pipelines/sales_inventory/
```

### Run the final calculation engine only

```bash
python -m inventory_cover.cli run-inventory-cover
```

### Run the full workflow

Use this when the source files are already in the expected incoming folders.

PowerShell / Windows:

```powershell
python -m inventory_cover.cli run-full-inventory-cover `
  --po-input-dir data/incoming/po_items `
  --po-min-files 2 `
  --po-max-files 10 `
  --sales-input-dir data/incoming/sales `
  --inventory-input-dir data/incoming/inventory `
  --mapping-input-dir data/reference/sales_inventory_mapping `
  --require-sales `
  --require-inventory `
  --allow-multiple-sales-files `
  --allow-multiple-inventory-files `
  --b2b-source google-sheets `
  --b2b-google-spreadsheet-id <google-spreadsheet-id> `
  --b2b-google-credentials-path secrets/google_oauth/credentials.json `
  --b2b-google-token-path secrets/google_oauth/token.json `
  --b2b-as-of-date 2026-07-02 `
  --b2b-lookback-days 2 `
  --sales-window-days 30 `
  --default-target-doh 30 `
  --min-free-gb 1 `
  --log-level INFO
```

Equivalent single-line command:

```bash
python -m inventory_cover.cli run-full-inventory-cover --po-input-dir data/incoming/po_items --po-min-files 2 --po-max-files 10 --sales-input-dir data/incoming/sales --inventory-input-dir data/incoming/inventory --mapping-input-dir data/reference/sales_inventory_mapping --require-sales --require-inventory --allow-multiple-sales-files --allow-multiple-inventory-files --b2b-source google-sheets --b2b-google-spreadsheet-id <google-spreadsheet-id> --b2b-google-credentials-path secrets/google_oauth/credentials.json --b2b-google-token-path secrets/google_oauth/token.json --b2b-as-of-date 2026-07-02 --b2b-lookback-days 2 --sales-window-days 30 --default-target-doh 30 --min-free-gb 1 --log-level INFO
```

Source-failure behavior for the full command:

```bash
python -m inventory_cover.cli run-full-inventory-cover --fail-fast
python -m inventory_cover.cli run-full-inventory-cover --continue-on-source-warning
python -m inventory_cover.cli run-full-inventory-cover --skip-source-pipelines
```

### Stage latest source files

This helper copies explicitly selected workbooks into the incoming folders before running pipelines.

```bash
python -m inventory_cover.cli stage-latest-inputs \
  --po-source <po-workbook-1.xlsx> <po-workbook-2.xlsx> \
  --b2b-source <b2b-dispatch-workbook.xlsx> \
  --sales-source <sales-workbook.xlsx> \
  --inventory-source <inventory-workbook.xlsx>
```

The command removes existing `.xlsx` files in the destination folders by default. Use `--keep-backups` to keep removed files under the configured backup root.

## Configuration

Configuration is read from process environment variables and, where implemented, from a local `.env` file. Keep all real values outside Git.

### B2B Google Sheets

```text
B2B_GOOGLE_SHEETS_ENABLED=false
B2B_GOOGLE_SPREADSHEET_ID=<google-spreadsheet-id>
B2B_GOOGLE_CREDENTIALS_PATH=secrets/google_oauth/credentials.json
B2B_GOOGLE_TOKEN_PATH=secrets/google_oauth/token.json
```

Google Sheets mode uses a Desktop OAuth client and readonly Sheets scope:

```text
https://www.googleapis.com/auth/spreadsheets.readonly
```

The first successful OAuth run writes:

```text
secrets/google_oauth/token.json
```

Treat both the OAuth client JSON and token JSON as secrets.

### Email Delivery

```text
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=<smtp-username>
SMTP_PASSWORD=<smtp-password-or-app-password>
SMTP_FROM=<sender@example.com>
SMTP_USE_TLS=true
SMTP_USE_SSL=false
SMTP_TIMEOUT_SECONDS=30

REPORT_EMAIL_TO=<recipient@example.com>
REPORT_EMAIL_CC=
REPORT_EMAIL_BCC=
REPORT_EMAIL_REPLY_TO=
REPORT_EMAIL_SUBJECT_PREFIX=Inventory Cover Report

INVENTORY_DASHBOARD_URL=<streamlit-dashboard-url>
```

`INVENTORY_DASHBOARD_URL` is optional. When set, the email body includes the dashboard link while keeping the Excel workbook as the official working report.

### Google Drive Upload

```text
GDRIVE_ENABLED=false
GDRIVE_AUTH_MODE=oauth_user
GDRIVE_FOLDER_ID=<google-drive-folder-id>
GDRIVE_SERVICE_ACCOUNT_JSON_PATH=secrets/google_drive/service_account.json
GDRIVE_SERVICE_ACCOUNT_JSON=
GDRIVE_OAUTH_CREDENTIALS_PATH=secrets/google_oauth/credentials.json
GDRIVE_OAUTH_TOKEN_PATH=secrets/google_oauth/drive_token.json
GDRIVE_REPORT_FILE_NAME=Inventory_Cover_Report_latest.xlsx
GDRIVE_AUDIT_FILE_NAME=Inventory_Cover_Backend_Audit_latest.xlsx
GDRIVE_UPLOAD_AUDIT=true
GDRIVE_FAIL_ON_UPLOAD_ERROR=false
```

Behavior:

- `GDRIVE_ENABLED=false` is the safe local default. When disabled, no Drive upload is attempted.
- `GDRIVE_AUTH_MODE=oauth_user` uses a local OAuth Desktop client and token.
- `GDRIVE_AUTH_MODE=service_account` uses service-account JSON content/path.
- Use OAuth user mode for upload to a folder in a user's My Drive.
- Use service-account mode for Shared Drive upload only when the service account has the required Shared Drive permissions.
- When `GDRIVE_FAIL_ON_UPLOAD_ERROR=false`, report generation remains successful even if Drive upload fails; the upload failure is audited.

### Streamlit Dashboard

For local dashboard development, copy:

```text
.streamlit/secrets.toml.example
```

to:

```text
.streamlit/secrets.toml
```

Required Streamlit secrets:

```toml
APP_PASSWORD = "<dashboard-password>"
GDRIVE_FOLDER_ID = "<google-drive-folder-id>"
GDRIVE_REPORT_FILE_NAME = "Inventory_Cover_Report_latest.xlsx"

[gdrive_service_account]
type = "service_account"
project_id = "<google-cloud-project-id>"
private_key_id = "<private-key-id>"
private_key = "-----BEGIN PRIVATE KEY-----\n<private-key>\n-----END PRIVATE KEY-----\n"
client_email = "<service-account-email>"
client_id = "<client-id>"
auth_uri = "https://accounts.google.com/o/oauth2/auth"
token_uri = "https://oauth2.googleapis.com/token"
auth_provider_x509_cert_url = "https://www.googleapis.com/oauth2/v1/certs"
client_x509_cert_url = "https://www.googleapis.com/robot/v1/metadata/x509/<service-account-email>"
```

Dashboard entrypoint:

```text
streamlit_app.py
```

## Inputs and Outputs

### Expected input locations

```text
data/incoming/po_items/                         PO Items exports
data/incoming/b2b_dispatch/                     B2B Dispatch Tracker workbook, Excel mode only
data/incoming/sales/                            Vendor Central Sales export(s)
data/incoming/inventory/                        Vendor Central Inventory export(s)
data/reference/sales_inventory_mapping/         Optional ASIN/SKU mapping workbook
data/reference/master_data/ASIN_Master.xlsx     Optional ASIN master for Pipeline 4
```

For full runs with `--b2b-source google-sheets`, no local B2B dispatch workbook is required.

### Latest output locations

```text
data/processed/po_items/latest/PO_Items_Team_Workbook_latest.xlsx
data/processed/po_items/latest/PO_Items_Backend_Audit_latest.xlsx

data/processed/b2b_dispatch/latest/B2B_Dispatch_Backend_Audit_latest.xlsx

data/processed/sales_inventory/latest/Sales_Backend_Audit_latest.xlsx
data/processed/sales_inventory/latest/Inventory_Backend_Audit_latest.xlsx
data/processed/sales_inventory/latest/Sales_Inventory_Run_Summary_latest.xlsx

data/processed/inventory_cover/latest/Inventory_Cover_Report_latest.xlsx
data/processed/inventory_cover/latest/Inventory_Cover_Backend_Audit_latest.xlsx
```

### Run folder pattern

Every pipeline creates a timestamped run folder:

```text
runs/<RUN_ID_YYYYMMDD_HHMMSS>/
```

Common run artifacts:

```text
runs/<RUN_ID>/inputs/
runs/<RUN_ID>/outputs/
runs/<RUN_ID>/logs/
runs/<RUN_ID>/metadata/run_metadata.json
runs/<RUN_ID>/validation/
```

Pipeline-specific examples:

```text
runs/<RUN_ID>/inputs/sales_inventory/sales/
runs/<RUN_ID>/inputs/sales_inventory/inventory/
runs/<RUN_ID>/inputs/sales_inventory/mapping/
runs/<RUN_ID>/outputs/sales_inventory/
runs/<RUN_ID>/logs/sales_inventory_pipeline.log
runs/<RUN_ID>/validation/sales_inventory_validation_issues.json
runs/<RUN_ID>/validation/sales_inventory_duplicates.json

runs/<RUN_ID>/inputs/inventory_cover/
runs/<RUN_ID>/outputs/inventory_cover/
runs/<RUN_ID>/logs/inventory_cover_pipeline.log
runs/<RUN_ID>/validation/inventory_cover_validation_issues.json
```

Raw input workbooks are copied into run folders. Original source workbooks are not mutated.

## Validation and Traceability

Validation is conservative. Structural failures stop a pipeline. Non-critical source drift is recorded as warnings where the pipeline can still produce a usable artifact.

Examples of hard failures:

- Missing required input folder where the source is required.
- No PO Items files.
- PO Items file count below `--min-files` unless `--allow-single-file` is used.
- PO Items file count above `--max-files` unless `--allow-more-than-max-files` is used.
- Multiple B2B Excel files unless `--allow-multiple-files` is used.
- No B2B target sheets found.
- B2B target sheet missing or failed header/date validation unless explicitly allowed.
- Sales and Inventory both missing.
- Multiple sales or inventory files unless the matching allow-multiple flag is used.
- Stale sales or inventory source under Pipeline 4 when `--strict-freshness` is used.

Examples of warnings:

- Non-standard PO Items file names.
- Missing optional Vendor Central export columns.
- Unknown extra Vendor Central source columns.
- Duplicate rows kept because deduplication is disabled.
- Optional ASIN master missing or unmatched.
- No B2B dispatch rows in the latest lookback window.
- Latest workbook copy cannot be replaced because the file is open.

Traceability artifacts include:

```text
Run_Summary
File_Audit
Sheet_Audit
Validation_Issues
Duplicates
Mapping_Audit
Processing_Guide
Source_Summary
Source_Row_Trace
Calculation_Audit
Run_Metadata
runs/<RUN_ID>/metadata/run_metadata.json
runs/<RUN_ID>/validation/*.json
runs/<RUN_ID>/logs/*.log
```

Pipeline 4 copies the exact source backend workbooks it consumed into `runs/<RUN_ID>/inputs/inventory_cover/`.

## Email Delivery

Email delivery is optional and explicit. No email is sent unless `--send-email` is provided.

Dry-run without SMTP delivery:

```bash
python -m inventory_cover.cli run-inventory-cover --send-email --email-dry-run
python -m inventory_cover.cli run-full-inventory-cover --send-email --email-dry-run
```

Send through SMTP:

```bash
python -m inventory_cover.cli run-inventory-cover --send-email
python -m inventory_cover.cli run-full-inventory-cover --send-email
```

Only the run-specific team workbook is attached by default:

```text
runs/<RUN_ID>/outputs/inventory_cover/Inventory_Cover_Report_<RUN_ID>.xlsx
```

Each email attempt writes:

```text
runs/<RUN_ID>/notifications/email_delivery.json
runs/<RUN_ID>/logs/email_delivery.log
```

The audit JSON records sanitized SMTP settings and does not record SMTP passwords.

## Google Drive and Streamlit Dashboard

Google Drive is a handoff layer between the local pipeline and the dashboard. The local pipeline remains the producer of the official Excel report.

When Drive upload is enabled, the latest workbook is uploaded or replaced in the configured private Drive folder. If `GDRIVE_UPLOAD_AUDIT=true`, the backend audit workbook is uploaded as well.

Expected stable Drive filenames:

```text
Inventory_Cover_Report_latest.xlsx
Inventory_Cover_Backend_Audit_latest.xlsx
```

Drive upload audit artifacts:

```text
runs/<RUN_ID>/notifications/google_drive_upload.json
runs/<RUN_ID>/logs/google_drive_upload.log
```

The Streamlit dashboard:

- reads `Inventory_Cover_Report_latest.xlsx` from Google Drive;
- is password-protected;
- is read-only;
- displays Drive modified time and file metadata;
- renders KPIs, risk buckets, priority rows, filters, charts, no-sales rows, and available audit fields;
- provides a download of the official Excel workbook;
- does not read local `data/processed/...` files when deployed on Streamlit Community Cloud.

Do not commit generated reports or raw business files to make the dashboard work. Upload the official latest workbook to Drive instead.

## Testing

Install development dependencies:

```bash
python -m pip install -e ".[dev]"
```

Run tests:

```bash
python -m pytest
```

The tests use synthetic Excel fixtures and do not depend on private business files.

## Git Hygiene and Secrets

Do not commit:

```text
.env
.env.*
.streamlit/secrets.toml
secrets/
credentials.json
token.json
*.oauth.json

data/incoming/
data/reference/
data/processed/
data/archive/
runs/
logs/
context_dumps/

*.xlsx
*.xls
*.xlsm
*.log
~$*
```

Operational rules:

- Keep SMTP credentials, OAuth credentials, OAuth tokens, service-account JSON, Streamlit secrets, Drive folder IDs, spreadsheet IDs, and generated business files outside Git.
- Use placeholders in documentation and examples.
- Rotate secrets immediately if they are pasted into a prompt, committed to Git, sent over chat, or included in a context dump.
- The context used to prepare this README contained credential-bearing material, including service-account/private-key and OAuth token material. Treat those exposed credentials as compromised and rotate them before production use.

## Operational Notes

This system is a reporting engine. It produces an inventory-cover snapshot from the latest available source artifacts.

It does not:

- forecast demand;
- create purchase orders automatically;
- model lead times;
- make pricing decisions;
- update Shopify, Amazon Vendor Central, Google Sheets, or any ERP system;
- replace source-of-truth business systems.

Operational discipline:

- Close latest Excel files before rerunning if latest-copy replacement fails.
- Treat `data/processed/.../latest/` as the stable interface layer.
- Treat `runs/<RUN_ID>/` as the audit trail.
- Review `Validation_Issues`, `Source_Summary`, and run logs before using the report for replenishment escalation.
- Use `--strict-freshness` when stale sales or inventory sources must block the run.

## Context Dump for Review

A context dump can be generated with:

```bash
python scripts/dump_py_to_txt.py
```

The dump is written to:

```text
context_dumps/
```

It is intended for review and excludes business data, run outputs, caches, logs, and binary Excel files. Do not include secrets, tokens, private keys, raw business files, or generated reports in any shared context dump.
