# Step 4 - Report Delivery & Permanent Link Infrastructure

### Rationale

Two separate concerns here that I'm keeping intentionally decoupled: getting permanent URLs for the reports, and actually emailing them out.

Permanent URLs: CloudFront distribution in front of the reports S3 bucket. Pre-signed URLs have a hard 7-day max so they're out. Making the bucket public would work but that's a security anti-pattern I don't want anywhere near this. CloudFront with Origin Access Control (OAC) is the clean middle ground. The bucket stays locked down, CloudFront is the only thing that can read from it, and the URLs like `https://<dist>.cloudfront.net/reports/2024/01/15/report.pdf` never expire. Using OAC specifically, not the older OAI mechanism that AWS has been deprecating.

Email delivery goes through SES. I'm putting the recipient list in SSM Parameter Store rather than Lambda environment variables so the ops team can update who gets the report without needing a Terraform apply. The mailer is a separate Lambda from the reporter on purpose. If SES throttles or bounces, I want to retry email delivery without re-generating the entire report. Keeping them independent makes that possible.

For the trigger, the mailer watches for S3 object creation events on the `reports/` prefix filtered to `.json` files. Since the reporter writes JSON last (after HTML and PDF), the JSON upload acts as a natural completion signal. This decouples the mailer from the reporter's execution timing entirely.

### Prompt

Continue building the DNS log processing pipeline. You have an S3 bucket `dns-pipeline-reports-${var.account_id}` where daily reports are written.

Build the delivery layer.

**CloudFront Distribution**

- Origin: `dns-pipeline-reports-${var.account_id}` S3 bucket
- Origin access: OAC (Origin Access Control), not OAI
- Price class: PriceClass_100 (US/EU only, cheapest tier)
- Default cache behavior:
  - Allowed methods: GET, HEAD
  - Cache policy: CachingOptimized (managed policy)
  - Viewer protocol policy: redirect-to-https
- No custom domain, no ACM cert (use the default cloudfront.net domain)
- Update the S3 bucket policy to allow `s3:GetObject` only from this CloudFront distribution's service principal using the OAC condition

Output the CloudFront distribution ID and domain name as Terraform outputs.

**SSM Parameter**

Create an SSM Parameter at path `/dns-pipeline/report-recipients` of type `StringList`. Default value: `["ops@example.com"]`. Mark it as not sensitive (StringList, not SecureString).

**Mailer Lambda**

Function name: `dns-pipeline-mailer`  
Runtime: Node.js 20  
Memory: 256MB  
Timeout: 30s  
Trigger: S3 event notification on `dns-pipeline-reports-${var.account_id}`, prefix `reports/`, suffix `.json` (fires once per report set since JSON is written last and acts as the completion signal)

The Lambda does the following:

1. Parse the S3 event to extract the object key
2. Derive the report date from the key path (`reports/YYYY/MM/DD/report.json` → `YYYY-MM-DD`)
3. Construct CloudFront URLs for all three files using the distribution domain from env var `CLOUDFRONT_DOMAIN`:
   - `https://${CLOUDFRONT_DOMAIN}/reports/YYYY/MM/DD/report.json`
   - `https://${CLOUDFRONT_DOMAIN}/reports/YYYY/MM/DD/report.html`
   - `https://${CLOUDFRONT_DOMAIN}/reports/YYYY/MM/DD/report.pdf`
4. Read recipients from SSM Parameter `/dns-pipeline/report-recipients` (GetParameter call, not cached; always fetch fresh)
5. Send one SES email per recipient (not BCC, separate sends so bounces are individually traceable). Use `SendEmail` not `SendRawEmail`.

Email format:
- Subject: `DNS Report - {YYYY-MM-DD}`
- Body (HTML): a minimal HTML email with the three links clearly labeled. No images, no tracking pixels, no external assets. Inline styles only.
- Body (Text): plain text fallback with the same three URLs on separate lines

IAM role: `ses:SendEmail` scoped to the SES identity ARN (a variable `var.ses_identity_arn`), `ssm:GetParameter` on the specific parameter path, `s3:GetObject` on the reports bucket (needed to verify the object exists before emailing, a defensive check).

The SES identity (domain or email) is pre-verified out of band. Expose `var.ses_identity_arn` and `var.ses_from_address` as input variables.

No comments in the handler code. Structure the handler with named internal functions: `deriveReportDate(key)`, `buildReportUrls(date)`, `fetchRecipients()`, `sendReport(recipient, date, urls)`.

Output as: `cloudfront.tf`, `ssm.tf`, `lambda_mailer.tf`, `mailer/index.mjs`.
