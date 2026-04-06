# Step 2 - Stream Consumer & Indexing Layer

### Rationale

Now that Kinesis is receiving data, the consumer needs to do two things: dump every raw record to S3 (for replay and auditing down the road) and write indexed entries to DynamoDB so the reporting step can query efficiently. Went with DynamoDB over RDS/Aurora because the reporting queries are narrow and predictable: top resolvers, total counts, origin distribution. No need for relational joins or ad-hoc SQL. DynamoDB at PAY_PER_REQUEST pricing will handle this workload for a fraction of what Aurora Serverless would cost.

The key schema took a bit of thought. There are three questions the report needs answered:
1. Which domain had the highest resolution count in a 24hr window?
2. What was the total resolution count for that window?
3. What were the resolution origins (source IPs)?

I'm structuring items with `PK = DATE#YYYY-MM-DD` and `SK = DOMAIN#<query_name>` for domain stats. A GSI sorted by `resolution_count` gives me the "top domains" query without ever doing a table scan. Origins get their own item type: same PK pattern, `SK = ORIGIN#<source_ip>`.

For the counters, using DynamoDB's `ADD` expression on `UpdateItem` is critical. Multiple Lambda invocations will process Kinesis shards concurrently, so PutItem would create race conditions on the count values. `ADD` handles atomic increments natively.

The Kinesis trigger is configured with bisect-on-error so one bad record in a batch doesn't force the entire batch to retry. Failed records get logged individually and reported via `batchItemFailures`.

### Prompt

Continue building the DNS log processing pipeline from Step 1. You have a Kinesis stream `dns-pipeline-logs-stream` and an S3 bucket `dns-pipeline-raw-logs-${var.account_id}`.

Build the stream consumer layer. All code in Node.js 20. No comments in the code.

**DynamoDB Table**

Table name: `dns-pipeline-index`  
Billing: PAY_PER_REQUEST  
Partition key: `pk` (String)  
Sort key: `sk` (String)  
GSI name: `date-count-index`  
  - Partition key: `pk`  
  - Sort key: `resolution_count` (Number)  
  - Projection: ALL  

TTL attribute: `expires_at`, set to 90 days from the record's date. This keeps storage costs in check automatically.

**Consumer Lambda**

Function name: `dns-pipeline-consumer`  
Runtime: Node.js 20  
Memory: 512MB  
Timeout: 60s  
Trigger: Kinesis stream `dns-pipeline-logs-stream`  
  - Batch size: 500  
  - Bisect batch on function error: true  
  - Starting position: TRIM_HORIZON  
  - Parallelization factor: 2 (allows parallel processing within a shard)  

The Lambda does the following for each record in the batch:

1. Decode the base64 Kinesis data and parse as JSON
2. Write the raw record to S3 at key: `raw/{YYYY}/{MM}/{DD}/{source_ip}/{timestamp}-{random_suffix}.json`
3. Issue a DynamoDB `UpdateItem` with:
   - `PK = DATE#<date-portion-of-timestamp>`
   - `SK = DOMAIN#<query_name>`
   - `ADD resolution_count 1`
   - `SET last_seen = :ts, query_type = :qt` (only sets, does not overwrite resolution_count)
   - `SET expires_at = :ttl` where ttl is unix epoch 90 days from the record date
4. Issue a second DynamoDB `UpdateItem` with:
   - `PK = DATE#<date-portion-of-timestamp>`
   - `SK = ORIGIN#<source_ip>`
   - `ADD request_count 1`
   - `SET last_active = :ts`
   - Same TTL logic

Both DynamoDB writes must use `UpdateItem` with `ADD` for counters. Never use `PutItem` for these. Race conditions from concurrent Lambda invocations are not acceptable.

The Lambda must collect all per-record failures, log them as structured JSON to CloudWatch, and report them via Kinesis bisect failure response format (`batchItemFailures`). A single failed record must not cause the entire batch to retry.

IAM role for this Lambda: `s3:PutObject` on the raw bucket, `dynamodb:UpdateItem` on the index table, `kinesis:GetRecords`, `kinesis:GetShardIterator`, `kinesis:DescribeStream`, `kinesis:ListShards` on the stream. Nothing else.

Output this as: `lambda_consumer.tf` (Terraform) and `consumer/index.mjs` (the Lambda handler). The handler should be a proper ES module with named helper functions, not a single monolithic handler function.
