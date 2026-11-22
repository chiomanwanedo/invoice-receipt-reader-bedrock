# Invoice and Receipt Reader on Amazon Bedrock

Reads made-up invoices and receipts (PDF, PNG, JPEG) with Amazon Nova, extracts the key fields and line items as structured data, and **checks the maths** before anything goes into the accounts. Documents that don't add up are sent to a person instead.

Built as part of Cloudboosta's *AI-Native Cloud* programme (Week 2 assignment).

## How it works

1. A document goes to **Amazon Nova** through the Bedrock Converse API, which returns the supplier, VAT number, invoice number, dates, currency, line items, subtotal, VAT and total as JSON
2. Code then **validates** the result:
   - line totals add up to the subtotal
   - VAT worked out from each line's rate matches the VAT total
   - subtotal + VAT = total
   - dates are valid
   - the supplier VAT number is in the right format
3. If a check fails, it retries once; if it still fails, the document is marked **needs_review** for a bookkeeper

The model reads the document; **plain code checks the numbers**. The AI is never trusted to do the arithmetic.

## Model comparison (10 documents: 6 invoices, 4 receipts)

| Model | Field accuracy | Docs fully correct | Status as expected | Cost per 1,000 docs |
|---|---|---|---|---|
| **nova-lite-text** | 98.2% | 9/10 | 10/10 | **$0.34** |
| nova-pro-text | 98.2% | 8/10 | 9/10 | $5.11 |
| nova-lite-tool | 98.2% | 9/10 | 10/10 | $0.37 |

Full results and misses: [comparison.md](comparison.md)

## My recommendation

**nova-lite-text.** Same accuracy as Nova Pro at about **15x less cost**. Nova Pro also wrongly flagged a valid receipt for review.

**The flagged invoice (05):** every model flagged it, because the VAT worked out from the line rates is £82.90 but the invoice charges £72.90. That is an error **on the invoice itself**, not a model failure, so a bigger model would not help. A finance team should hold payment, check it against the original, and ask the supplier for a corrected invoice.

## Screenshots

**The Ledgerline homepage**

![Homepage](screenshots/homepage.png)

**Reading all 10 documents with Nova Lite: 9 ok, 1 sent for review, $0.000337 per document**

![Terminal run](screenshots/terminal-run.png)

**A document that passes every check**

![Passed](screenshots/passed.png)

**A document sent to a person, with the failing row highlighted**

![Needs review](screenshots/needs-review.png)

## The web app (Ledgerline Reader)

Browser → **CloudFront** (HTTPS) → **private S3 bucket**

Browser → **API Gateway** (CORS limited to the site) → **Lambda** (checks a passcode) → **Amazon Nova Lite**

- Made-up documents only; nothing is stored
- The Lambda may call **only Nova Lite**: its IAM policy names that one model, with no wildcards
- The passcode lives in an environment variable, never in the code or the page
- The bucket policy allows only this one CloudFront distribution (AWS:SourceArn)

## Files

| File | Purpose |
|---|---|
| extract.py | Reads each document with Nova, validates the result, retries, writes results and a log |
| compare.py | Scores each model's output against the ground truth and writes comparison.md |
| make_samples.py | Generates the fictional sample invoices and receipts |
| ground_truth.json | The correct values for every sample document |
| samples/ | The 10 made-up documents |
| out/ | Results and run logs for each model |
| web/ | The Ledgerline website, Lambda function and IAM/CloudFront config |
| requirements.txt | Python libraries used |

## Running it

    pip install -r requirements.txt
    python3 extract.py samples --model nova-lite
    python3 extract.py samples --model nova-pro
    python3 extract.py samples --model nova-lite --mode tool
    python3 compare.py

IDs in web/ use placeholders (ACCOUNT_ID, BUCKET_NAME, DISTRIBUTION_ID, OAC_ID, YOUR_API_URL). All AWS resources were deleted after the lab.

## Skills

Amazon Bedrock · Amazon Nova Lite and Pro · Converse API · Structured output and tool use · Output validation · Model evaluation · Cost comparison · AWS Lambda · API Gateway · CloudFront · S3 · IAM least privilege
