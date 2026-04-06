# Step 3 - Report Generation Engine

### Rationale

This Lambda runs once a day, pulls data from DynamoDB through the GSI, and spits out three report formats. The biggest decision at this stage is where these reports get stored and how they stay accessible. The problem statement says links need to last months or years, which immediately rules out pre-signed S3 URLs (they max out at 7 days). A CloudFront distribution sitting in front of the reports S3 bucket solves this cleanly: CloudFront URLs don't expire, and I can scope access through OAC so the bucket itself stays private.

For PDF generation, going with `puppeteer-core` paired with the `@sparticuz/chromium` Lambda layer. Tried wkhtmltopdf on Lambda in past projects and it's brittle, especially on Amazon Linux 2023. The Sparticuz Chromium layer on ARM64 is well-maintained and produces much better output. The tradeoff is memory: Chromium needs ~2GB, so this Lambda gets 2048MB. That's fine since it only runs once per day.

The actual data retrieval is straightforward. Three DynamoDB queries against the GSI: top domains sorted by count, total resolution sum (paginate through everything), and origin IPs from the main table. No scans, no Athena (can't justify Athena's per-query cost at this budget level for a daily job).

Triggering this at 00:30 UTC gives the consumer Lambda a solid 30-minute buffer after the sync window closes to finish processing the spike backlog.

### Prompt

Continue building the DNS log processing pipeline. You have a DynamoDB table `dns-pipeline-index` with GSI `date-count-index`.

Build the daily report generation Lambda. Runtime: Node.js 20, ARM64 architecture. Memory: 2048MB (needed for Chromium). Timeout: 300s.

**Report Data**

The Lambda receives an EventBridge event with `{"report_date": "YYYY-MM-DD"}` or defaults to yesterday's date if the field is absent.

Query DynamoDB to get:

1. **Top domains**: Query GSI `date-count-index` with `pk = DATE#<date>`, sort by `resolution_count` descending. Take the top 20 results where `sk` begins with `DOMAIN#`.
2. **Total resolutions**: Sum of all `resolution_count` values for that date (from the same GSI query, paginated fully).
3. **Origins**: Query main table with `pk = DATE#<date>` and `sk` begins with `ORIGIN#`. Return all results sorted by `request_count` descending.

**Report Structure (shared across all formats)**

```
DNS Resolution Report - {date}
Generated at: {ISO timestamp}

Summary
  Highest single-domain resolutions: {domain} - {count}
  Total resolutions (all domains): {count}
  Unique source origins: {count}

Top 20 Domains by Resolution Count
  rank | domain | query_type | resolutions | last_seen

Top Origin IPs
  rank | source_ip | requests | last_active
```

**Output Formats**

Generate all three from the same data object:

1. **JSON**: serialize the structured data object directly. Include a `generated_at` ISO timestamp field and a `report_date` field at the root.

2. **HTML**: a self-contained single-file HTML report. No external CDN dependencies. Inline all styles. Use a clean monospace aesthetic with a dark background (`#0d0d0d`), green accent (`#00ff88`), and white text. The HTML must render correctly when opened offline.

3. **PDF**: render the HTML above using `puppeteer-core` with `@sparticuz/chromium`. A4 format, print background true, margins 20mm on all sides.

**Storage**

Upload all three files to S3 bucket `dns-pipeline-reports-${var.account_id}` under prefix `reports/{YYYY}/{MM}/{DD}/`:
- `report.json`
- `report.html`
- `report.pdf`

Set `ContentType` correctly for each. Set `CacheControl: public, max-age=31536000` on all three (they are immutable once written).

**Lambda Layer**

Add the `@sparticuz/chromium` ARM64 layer. The exact ARN for `us-east-1` is a variable; do not hardcode it. Expose it as `var.chromium_layer_arn`.

The handler must export a single `handler` function. Internal logic must be split into: `queryReportData(date)`, `buildHtml(data)`, `generatePdf(html)`, `uploadReports(date, json, html, pdf)`. These are not exported, just internal named functions.

No comments in the code. No `console.log`; use structured `console.info` with JSON objects only.

Output as: `lambda_reporter.tf` and `reporter/index.mjs`.
