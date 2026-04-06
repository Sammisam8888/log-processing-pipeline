# Step 5 - Observability, Cost Guardrails & Final Wiring

### Rationale

There's no point building a pipeline that can theoretically handle 100K/s if I have no way of knowing whether it actually is. Silent data loss during the spike window would be catastrophic, and I wouldn't even know until someone checks the daily report and notices gaps.

So: a CloudWatch dashboard with the four metrics that actually matter. Kinesis incoming records rate shows if data is arriving. Iterator age is the critical one; if that number starts climbing, the consumer can't keep up with the stream and we're falling behind. Lambda error rate on the consumer catches processing failures. DynamoDB consumed WCU tells me if we're anywhere near throttling territory. Four widgets, one dashboard, covers 90% of operational awareness.

On the cost side, I'm setting an AWS Budget alarm at $700 with email notification. The hard ceiling is $800 so I want the warning before we're already over. It's a few lines of Terraform and it could save the project from a billing surprise, especially since Kinesis on-demand pricing scales with throughput. Would be negligent not to have it.

Last thing: wiring up all the environment variables across the Lambdas with proper Terraform references instead of hardcoded strings. Also adding a comprehensive `outputs.tf` with every URL and ARN that an operator would need after deploy. Rounding this out with a quick README covering deploy steps and basic smoke testing.

### Prompt

This is the final step for the DNS log processing pipeline. Wire everything together and add operational infrastructure.

**CloudWatch Dashboard**

Dashboard name: `dns-pipeline-ops`

Add four widgets in a 2x2 grid:

1. **Kinesis Incoming Records**: metric `IncomingRecords` on stream `dns-pipeline-logs-stream`, period 60s, stat Sum. Title: "Ingest Rate (records/min)"

2. **Kinesis Iterator Age**: metric `GetRecords.IteratorAgeMilliseconds`, period 60s, stat Maximum. Title: "Consumer Lag (ms)" - add an annotation line at 30000ms (30 seconds) as a warning threshold

3. **Consumer Lambda Errors**: metric `Errors` on function `dns-pipeline-consumer`, period 300s, stat Sum. Title: "Consumer Errors (5m)"

4. **DynamoDB Consumed WCU**: metric `ConsumedWriteCapacityUnits` on table `dns-pipeline-index`, period 60s, stat Sum. Title: "DynamoDB Write Units"

**CloudWatch Alarm**

Alarm name: `dns-pipeline-consumer-lag`  
Metric: `GetRecords.IteratorAgeMilliseconds` on the Kinesis stream  
Stat: Maximum, Period: 300s  
Threshold: > 60000 (60 seconds of lag)  
Evaluation periods: 2  
Action: SNS topic `dns-pipeline-alerts` (create this topic, expose the ARN as output)  

**AWS Budget**

Budget name: `dns-pipeline-monthly`  
Amount: $700 USD  
Time unit: MONTHLY  
Budget type: COST  
Cost filter: tag `Project = dns-pipeline` (this means all resources in this project must be tagged with `Project = dns-pipeline`; add this as a default tag in the Terraform provider block)  
Notification: email to `var.budget_alert_email` at 90% actual threshold

**Environment Variable Wiring**

Ensure the following are correctly set on each Lambda using Terraform references (not hardcoded strings):

- `dns-pipeline-ingestor`: `KINESIS_STREAM_NAME = aws_kinesis_stream.main.name`
- `dns-pipeline-consumer`: `RAW_BUCKET = aws_s3_bucket.raw.id`, `DYNAMO_TABLE = aws_dynamodb_table.index.name`
- `dns-pipeline-reporter`: `DYNAMO_TABLE`, `REPORTS_BUCKET = aws_s3_bucket.reports.id`, `CHROMIUM_LAYER_ARN = var.chromium_layer_arn`
- `dns-pipeline-mailer`: `CLOUDFRONT_DOMAIN = aws_cloudfront_distribution.reports.domain_name`, `SES_FROM = var.ses_from_address`, `SSM_RECIPIENTS_PATH = /dns-pipeline/report-recipients`

**Terraform Outputs**

Add a final `outputs.tf` that exposes:
- `ingest_endpoint`: the API Gateway invoke URL
- `cloudfront_domain`: the CloudFront domain for report links
- `alerts_topic_arn`: the SNS topic ARN
- `dashboard_url`: constructed CloudWatch dashboard URL (use `https://console.aws.amazon.com/cloudwatch/home?region=${var.aws_region}#dashboards:name=dns-pipeline-ops`)

**Final validation checks to perform before outputting Terraform**

1. Confirm no Lambda has `*` in its IAM policy actions or resources
2. Confirm all S3 buckets have `block_public_acls = true` and `block_public_policy = true`
3. Confirm the reports bucket does NOT have public access; CloudFront OAC is the only access path
4. Confirm the DynamoDB table has TTL enabled on `expires_at`
5. Confirm EventBridge rules are in state `ENABLED`

Output as: `monitoring.tf`, `budget.tf`, final updated `outputs.tf`. Also output a `README.md` with: the architecture diagram in ASCII, the deploy sequence (`terraform init → plan → apply`), and the three post-deploy verification steps (send a test log to the ingest endpoint, check DynamoDB for the record, manually trigger the reporter Lambda with a test event).
