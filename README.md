# InvoiceGuard NAS

**An AI-assisted invoice review Skill for UGREEN NAS.**

InvoiceGuard NAS helps small businesses review invoice documents stored in an authorised folder on a UGREEN NAS. It extracts the key fields, separates identical files from likely duplicate invoices, flags anything that needs a closer look, and prepares an evidence-based report for a human to review.

## What it does

- Discovers invoice documents within a folder or scope that the user authorises.
- Extracts supplier, invoice number, invoice date, due date, currency, subtotal, tax and total.
- Identifies **identical files** separately from **potential duplicate invoices** (different files describing the same invoice).
- Flags missing information, inconsistent fields and unusual amounts.
- Prepares a structured report that separates verified information, potential issues and missing information.
- Optionally saves the report, only when the user asks and approves.

## How it works

The Skill is defined in [`SKILL.md`](SKILL.md) and delegates each step to an agent from the UGREEN capability catalogue:

| Step | Agent | Capability |
|---|---|---|
| 1. Discover invoice documents | `file-agent` | `ug-filesystem` / `ug-filemgr` (read-only discovery) |
| 2. Extract fields and assess potential duplicates | `document-agent` | `ug-document` (invoice schema extraction) |
| 3. Check for identical files | `file-agent` | `ug-filesystem` / `ug-filemgr` |
| 4. Assemble the review report | Skill itself | Combines verified results from steps 1–3 |
| 5. Save the report (optional) | `knowledge-agent` | `ug-knowledge` (save text) |

Before starting, the Skill asks for the folder or search scope, any supplier or date filters, and whether the report should be saved. It never invents locations, filenames or invoice details, and it reports empty or inaccessible results honestly.

## Usage

Once the Skill is installed on a UGREEN NAS, ask the assistant something like:

- "Review the invoices in my Accounts/2026 folder."
- "Check my supplier invoices for duplicates."
- "Prepare an invoice audit report for October and save it."

## Safety and data handling

InvoiceGuard NAS is read-only by design. It does **not**:

- approve or reject invoices,
- initiate payments, or
- delete, move, rename, tag or modify source documents.

Flagged anomalies are signals for review, not proof of fraud. Saving a report is optional and needs an explicit user request.

## Validation status

The package passed the UGREEN Skill Kit static checker with zero errors and zero warnings.

**Important:** static validation does not establish successful installation, runtime compatibility or operation on a physical UGREEN NAS. Those tests are still outstanding.

## Repository contents

| File | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Skill metadata, required inputs, workflow, completion rules and safety boundaries |
| `README.md` | This overview |

Built with the UGREEN Uliya Skill Kit. Current release: `v1.0.0`.
