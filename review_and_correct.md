# review_and_correct.md

## Identified Risk: IAM Overpermissioning via Wildcard Resource in Lambda Roles

### The Hallucination Pattern

When generating IAM roles for Lambda functions, agents consistently produce policies that look like this:

```json
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:UpdateItem",
    "dynamodb:GetItem",
    "dynamodb:Query"
  ],
  "Resource": "*"
}
```

The actions look fine on the surface, they're appropriately scoped to specific operations. But the `Resource: "*"` is the real problem. With this policy, the Lambda can write to every DynamoDB table in the entire AWS account, not just the one it's supposed to interact with. If a dependency gets compromised or there's a logic bug, the blast radius extends to tables belonging to completely unrelated services.

This happens because most IAM examples out there use `*` for convenience, and the pattern gets replicated unless you're very explicit about wanting scoped resource ARNs.

### Why It's Particularly Dangerous Here

In this pipeline specifically, the consumer Lambda has `dynamodb:UpdateItem` permissions. If the resource is set to `*` and someone manages to inject crafted payloads into the Kinesis stream, a bug in the handler logic could result in writes to arbitrary tables across the account. What should be a contained ingestion issue suddenly becomes account-wide data corruption.

### The Instruction I Added to Prevent It

Across all five prompt files, every IAM section explicitly specifies both the actions AND the target resource ARN using Terraform references. For example, in Step 2:

> IAM role for this Lambda: `s3:PutObject` on the raw bucket, `dynamodb:UpdateItem` on the index table, `kinesis:GetRecords`, `kinesis:GetShardIterator`, `kinesis:DescribeStream`, `kinesis:ListShards` on the stream. **Nothing else.**

And in Step 5, there's a hard validation gate before the Terraform output:

> Confirm no Lambda has `*` in its IAM policy actions or resources

This forces usage of `aws_dynamodb_table.index.arn` and `aws_s3_bucket.raw.arn` as resource values, and gives a concrete checklist item to verify against the generated output.

### Secondary Risk Caught: Pre-signed URL Expiry for Report Links

Another common mistake I anticipated: when asked to make S3 files "accessible for months or years," the instinct is to generate `getSignedUrl()` calls with a long expiry. Problem is, S3 pre-signed URLs have a hard maximum of 7 days. No amount of configuration changes that. So they fundamentally cannot satisfy the "accessible for months or years" requirement.

I addressed this in Step 4 by explicitly ruling out pre-signed URLs in the rationale and mandating CloudFront with OAC as the access pattern:

> Not pre-signed URLs (they expire)... CloudFront URLs never expire and are publicly readable via CloudFront.

This steers toward the architecturally correct permanent-link solution rather than the more familiar but inadequate pre-signed URL approach.
