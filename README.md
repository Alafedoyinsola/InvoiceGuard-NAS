\# InvoiceGuard NAS



\*\*An AI-assisted invoice review Skill for UGREEN NAS.\*\*



InvoiceGuard NAS is designed to help small businesses review invoice documents stored within an authorised NAS folder.



\## Intended capabilities



\- Discover invoice documents within a user-authorised folder.

\- Extract supplier, invoice number, invoice date, due date, currency, subtotal, tax and total.

\- Identify identical files separately from potential duplicate invoices.

\- Flag missing information, inconsistent fields and unusual amounts.

\- Prepare an evidence-based report for human review.



\## Safety and data handling



InvoiceGuard NAS is designed for read-only invoice inspection.



It does not automatically approve or reject invoices, initiate payments, or delete, move, rename or modify source documents.



Potential anomalies are review signals, not proof of fraud. Saving a report is optional and requires the appropriate user request and approval.



\## Implementation



The Skill is authored using the UGREEN Uliya Skill Kit and its capability catalogue. Its workflow separates file discovery, document extraction, identical-file checks and report preparation.



\## Validation status



The package passed the UGREEN Skill Kit static checker with zero errors and zero warnings.



\*\*Important:\*\* Static validation does not establish successful installation, runtime compatibility or operation on a physical UGREEN NAS. Those tests remain outstanding.



\## Project status



Initial release: `v1.0.0`



\## Repository contents



\- `SKILL.md` — Skill instructions and workflow definition.

\- `README.md` — Project overview, capabilities and validation status.

