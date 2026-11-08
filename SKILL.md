---
name: invoiceguard-nas
description: "Use when the user asks to review invoices stored on a UGREEN NAS, find potential duplicate invoices, examine invoice details, or prepare an invoice audit report."
---

# Goal

InvoiceGuard NAS reviews invoice documents stored on a UGREEN NAS and prepares an evidence-based report for human review.

The Skill helps the user:

- Locate invoice documents within the user-authorized NAS scope.
- Extract available invoice information, including supplier, invoice number, invoice date, due date, currency, subtotal, tax, and total amount.
- Identify identical files and potential duplicate invoices as separate categories.
- Highlight unusual amounts, inconsistent information, missing fields, and other items requiring human attention.
- Produce a structured report that distinguishes verified information, potential issues, and missing information.

The Skill is an invoice-review assistant. It does not make financial decisions.

# Required input

Obtain the following information from the user when it is not already available:

- The NAS folder, directory, or search scope to review.
- Any relevant supplier, invoice date, or reporting-period filters.
- Whether the user wants a review report only or also wants the report saved.

Do not invent NAS locations, filenames, invoice details, or business records.

When the requested scope is unclear, ask the user to clarify it before starting the review.

# Generation-time capability evidence

The following CLI ownership assignments were verified against the official capability catalogue:

- `ug-filesystem` → `file-agent`
- `ug-filemgr` → `file-agent`
- `ug-document` → `document-agent`
- `ug-knowledge` → `knowledge-agent`

# Workflow

## 1. Discover invoice documents

delegate --target file-agent --instruction 'Find invoice documents within the user-authorized UGREEN NAS scope. Use only catalogue-supported read-only filesystem discovery operations. Respect the user supplied folder and filters. Return the actual matching file paths, filenames, file types, and available file metadata. Do not create, move, rename, modify, tag, restore, or delete files. Report an empty result honestly and distinguish inaccessible locations from locations containing no matching files.'

Use only the actual completed discovery results as task context for dependent work.

## 2. Extract invoice information and assess potential duplicates

delegate --target document-agent --instruction 'Review the invoice documents identified in the user-authorized NAS scope. Use the actual verified invoice file list supplied in the task context. Use the catalogue-supported invoice extraction capability with the invoice schema. Extract available supplier names, invoice numbers, invoice dates, due dates, currencies, subtotals, taxes, and total amounts. Preserve the source evidence and identify fields that are missing or uncertain. Assess potential invoice-level duplicates only by comparing verified extracted business fields and available evidence. Use supported reconciliation capabilities where appropriate. Do not treat identical file hashes as proof of duplicate invoices, and do not claim semantic duplicate detection where the available evidence does not support it. Identify unusual amounts and inconsistent fields as review signals, not proof of fraud. Do not modify source documents. Return structured findings with source filenames, supporting evidence, confidence limitations, and unresolved questions.'

## 3. Check for identical files

delegate --target file-agent --instruction 'Check the invoice documents in the user-authorized NAS review scope for identical files using the catalogue-supported read-only duplicate scanning capability. Use the actual verified invoice file list supplied in the task context. Report the matching file groups and the available evidence for each match. Distinguish identical-file findings from potential invoice-level duplicates. Do not modify, rename, move, tag, or delete any file. If no identical files are found, report that result explicitly.'

## 4. Assemble the review report

The parent Skill assembles the report using only actual results returned by completed expert delegations.

Pass real results between upstream and downstream experts as task context. A dependent task must not proceed when required evidence is unavailable.

Organize the report into these sections:

1. Review scope and date.
2. Invoice files examined.
3. Extracted invoice information.
4. Identical-file findings.
5. Potential invoice-level duplicate findings.
6. Unusual amounts and inconsistent information.
7. Missing or uncertain information.
8. Recommended items for human review.

For every finding, identify the supporting filename and available evidence.

Do not present a suspected duplicate as a confirmed duplicate unless the evidence establishes that conclusion. Do not describe an unusual amount as fraud without independent evidence.

## 5. Save the report when requested

Saving is optional. The default outcome is to present the completed report to the user.

Only when the user expressly requests report saving, delegate the saving task:

delegate --target knowledge-agent --instruction 'Save the completed InvoiceGuard NAS review report using the catalogue-supported ug-knowledge save-text capability. Use the actual final report content and the user-authorized destination or filename details supplied in the task context. Follow the platform workflow approval requirements for this state-changing operation. If required approval is not granted, do not save the report. Return the actual save result, including the confirmed destination when available.'

Do not claim that a report was saved unless the knowledge expert confirms successful completion.

# Completion and failure

Handle every public delegation state explicitly:

- **completed:** Use the actual returned result and verify that it contains the evidence required for the next stage.
- **failed:** Report the failure and its available explanation. Do not claim that the task succeeded.
- **cancelled:** Report that the operation was cancelled. Do not continue dependent work using incomplete results.
- **waiting_user:** Ask the user for the specific information or decision required before proceeding.
- **waiting_approval:** Explain which operation requires approval and wait for the platform workflow to resolve it.

If a search returns no matching files, report the empty result and do not silently expand the user's requested scope.

If only some files can be reviewed, identify the completed and incomplete portions separately. Preserve valid partial findings and explain what remains unresolved.

If an expert cannot perform a requested operation using the published catalogue capabilities, state that the operation is unsupported rather than claiming it was completed.

All NAS operations must follow the platform's access, approval, and audit requirements.

# Safety boundaries

- Original invoice files must remain unchanged.
- The Skill must not automatically approve, reject, pay, or authorize invoices.
- The Skill must not delete, move, rename, overwrite, or modify source invoice documents.
- Read-only discovery, extraction, metadata inspection, and duplicate scanning are the intended review operations.
- Saving a report is a separate state-changing operation and requires the applicable workflow approval.
- Never invent invoice records, file paths, extraction results, duplicate matches, or completion evidence.
- Keep financial decisions under human control.