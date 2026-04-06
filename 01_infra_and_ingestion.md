# Step 1 - Infrastructure Foundation & Ingestion Layer

### Rationale

First things first: nail down the infra shape and the ingestion contract before touching any application logic. The real challenge here isn't handling 5K/s at steady state, that's trivial. It's absorbing the 100K/s burst during a known 10-minute sync window without dropping records or blowing the budget.

Kinesis Data Streams in on-demand mode is the pick over MSK or self-managed Kafka. At this throughput profile, Kinesis comes out cheaper and I don't actually need Kafka's topic model or consumer group flexibility. The burst window is predictable (same time every day), so rather than relying on reactive autoscaling, I'll schedule a Lambda to bump shard count ~10 minutes before the window opens and scale back down after. Simple, deterministic, no surprises.

For the ingestion surface: a single HTTP API Gateway endpoint fronting a lightweight Lambda. Considered an ALB + Fargate stack briefly, but that blows through the $800/month ceiling once you factor in ALB hourly cost, NAT gateway, and the Fargate compute. Serverless keeps this pay-per-invocation.

One deliberate design choice: raw logs don't go to S3 directly from the ingestor. The path is Kinesis -> consumer Lambda -> S3. This way I get replay capability from Kinesis if the consumer has issues, without overcomplicating the edge ingestion function.

### Prompt

You are building a DNS log processing pipeline on AWS. The infrastructure must stay under $800/month total across all components. Do not suggest any solution involving MSK, EC2 fleets, NAT gateways, or managed Kafka. Use only serverless and consumption-based pricing where possible.

Build the following in Terraform (HCL). All resource names must use the prefix `dns-pipeline`. No hardcoded account IDs or region strings; use variables.

**Kinesis Data Stream**
- Create one Kinesis Data Stream named `dns-pipeline-logs-stream`
- Set billing mode to ON_DEMAND (handles the 100K/s spike without manual shard management)
- Retention period: 24 hours (S3 is the permanent store, no need for longer retention here)

**API Gateway + Ingestion Lambda**
- HTTP API (not REST API, cheaper) with a single POST route `/ingest`
- Lambda function `dns-pipeline-ingestor` (Node.js 20, 256MB, 10s timeout)
- The Lambda receives a JSON body with this exact shape:
  ```json
  {
    "timestamp": "ISO8601",
    "query_name": "string",
    "query_type": "A|AAAA|MX|CNAME|TXT",
    "source_ip": "string",
    "resolved_ip": "string",
    "response_code": "NOERROR|NXDOMAIN|SERVFAIL",
    "latency_ms": number,
    "metadata": {}
  }
  ```
- The Lambda must validate that `timestamp`, `query_name`, `source_ip`, and `resolved_ip` are present. Reject with 400 if any are missing.
- On valid input, put the record to Kinesis using the `source_ip` as the partition key (consistent sharding by origin). Do not batch inside the Lambda; one record per PutRecord call.
- IAM role for this Lambda must only have `kinesis:PutRecord` on the specific stream ARN. Nothing else.

**Pre-scale Lambda for spike window**
- Lambda function `dns-pipeline-shard-scaler` (Python 3.12, 128MB)
- This function calls UpdateShardCount on the stream. It doesn't need to be triggered right now; just create it with the right IAM permissions (`kinesis:UpdateShardCount`, `kinesis:DescribeStreamSummary`).
- EventBridge rule to trigger this at 23:50 UTC daily (10 minutes before the sync window assumed at midnight). The rule passes `{"action": "scale_up"}` as the event. Add a second rule at 00:15 UTC passing `{"action": "scale_down"}`.

**S3 Bucket for raw logs**
- Bucket name: `dns-pipeline-raw-logs-${var.account_id}`
- Versioning: disabled (logs are append-only, versioning adds cost for no benefit)
- Lifecycle rule: transition to GLACIER after 30 days, expire after 365 days
- Block all public access

Output the Terraform as separate files: `main.tf`, `variables.tf`, `outputs.tf`, `lambda_ingestor.tf`, `lambda_scaler.tf`, `kinesis.tf`, `s3.tf`. Do not produce a single monolithic file. Each file should only contain resources logically belonging to that layer.

Do not add any Terraform comments. Variable descriptions are fine, inline `#` comments in resource blocks are not.
