# DXR Cyber · October Revenue Reconciliation

Password-gated page (AES-256-GCM, PBKDF2-SHA256 600k) showing how October 2026 revenue was reconciled between
Salesforce and Business Central, what is still open per business unit, and the monthly close routine.

Only the encrypted gate (`index.html`) is committed. The plaintext is built from `../src/page.template.html`
and is git-ignored. To update: edit the template, then run `./publish.sh` (it asks for the password).
