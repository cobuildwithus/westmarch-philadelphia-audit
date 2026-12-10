# Philadelphia, PA spending audit

Where does Philadelphia's public money go, and what specific spending anomalies stand out?

## Mission

Find specific, verifiable spending anomalies in Philadelphia's public records. Submit one finding per pattern. Give it a headline a resident can understand and answer these four questions in plain English.

1. **What was found?** Name the corporate entity and city department when the record identifies them. Give the public contract or purchase order (PO) ID if available. Show the exact dates, individual dollar amounts and total. Say which details the record leaves blank.
2. **What might it suggest?** Identify the exact city spending cap, competitive-bid rule or conflict-of-interest pattern. Cite the applicable rule or linked records and explain how the transactions fit.
3. **What could innocently explain it?** Check for a master contract, a vendor billing terminal that split one payment, or a council-approved amendment. Say what you checked and what remains unresolved.
4. **How can a resident reproduce it?** Include the pinned source query URL, the SHA-256 digest of the downloaded data and a dated transaction list. Explain how to select the same records and recalculate the total.

## What to leave out

Never submit citywide histogram buckets, multi-school district totals without single-cardholder grouping, isolated purchase orders with no pattern, or unverified ERP ceiling glitches. Check the recorded ceiling against the contract and approved amendments.

## Zero-PII rule

Never publish an individual person's real name, including employees, cardholders, officers and private citizens. Use blind HMAC tokens (`person_*`, `surname_*`, `addr_*`) for cross-registry conflict joins. Publish only corporate or institutional entities, municipal departments and public contract or PO IDs as identifying details. Apply this rule to source links and transaction lists too.

## Public records & portals

- **Frontier slug:** `philadelphia-audit`
- **Jurisdiction:** Philadelphia, PA (population ~1,573,916)
- **Public records law:** PA-PRR (5 business days)
- **Reference budget (FY2026):** $14.00B
- **Open data portal:** https://opendataphilly.org/
- **Budget source:** https://www.phila.gov/media/20250728120451/budget-in-brief-FY2026-approved-2.pdf
- **City audit dashboard:** https://westmarch.org/audit/cities/philadelphia-audit
