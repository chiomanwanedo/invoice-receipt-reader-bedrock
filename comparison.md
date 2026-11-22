| Model | Field accuracy | Docs fully correct | Status as expected | Passed first try | Avg input tokens | Avg output tokens | Cost per doc (USD) | Cost per 1,000 docs | Avg seconds |
|---|---|---|---|---|---|---|---|---|---|
| nova-lite-text | 98.2% | 9/10 | 10/10 | 9/10 | 2561 | 362 | $0.00034 | $0.34 | 2.7 |
| nova-pro-text | 98.2% | 8/10 | 9/10 | 8/10 | 2839 | 420 | $0.00511 | $5.11 | 3.9 |
| nova-lite-tool | 98.2% | 9/10 | 10/10 | 9/10 | 2950 | 357 | $0.00037 | $0.37 | 2.9 |

**nova-lite-text misses:** 04_morrow_joinery_invoice.pdf: supplier_vat_number, invoice_number

**nova-pro-text misses:** 04_morrow_joinery_invoice.pdf: invoice_date; 06_fenwick_garden_invoice.pdf: invoice_date

**nova-lite-tool misses:** 04_morrow_joinery_invoice.pdf: supplier_vat_number, invoice_number


## My recommendation
Model: nova-lite-text
Cost per 1,000 documents: $0.34
What each model got wrong: nova-lite-text and nova-lite-tool missed the supplier VAT number and invoice number on invoice 04. nova-pro-text missed the invoice date on invoices 04 and 06, and wrongly flagged receipt 09 for review, at about 15x the cost ($5.11 per 1,000).
What the finance team should do with needs_review files: Hold payment and have a person check the file against the original. The invoice 05 flag was not a model problem, because all three models hit the same VAT mismatch, so the cheapest model is still the right choice. Send the defective invoice back to the supplier and ask for a corrected copy before paying.
