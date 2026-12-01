# Ultima Invoice App

Status: architecture prepared; no service deployed.

Proposed repository: `Ultima-Rechnungsapp`.

## Scope
Secure personal invoice workspace; upload PDFs/JPG/PNGs; private object storage; OCR/AI extraction; human review; searchable overview and filters; due-date reminders; status tracking; CSV/PDF export; audit history. Link to Ultima and Data Central only through scoped APIs.

## Extraction fields
Supplier, invoice number, invoice date, due date, currency, net amount, VAT, gross amount and line items. OCR confidence is stored; uncertain values require user confirmation. Never treat OCR as authoritative without review.

## Processing
Validate type/size → malware scan → private storage and checksum → approved OCR processor → normalize fields/confidence → human confirmation → save structured invoice → append audit event.

## Data entities
Invoice, InvoiceLine, FileObject and AuditEvent. Each invoice and file has an owner/tenant. Files are private and accessed via short-lived signed URLs.

## Safeguards
Strict tenant/owner checks; no public file URLs; secrets only in server-side secret store; no invoice data in Git or logs; GDPR export/deletion and retention; tests for malicious uploads, cross-user access, duplicate detection and parsing errors. No payment initiation unless a separate provider integration is explicitly approved.
