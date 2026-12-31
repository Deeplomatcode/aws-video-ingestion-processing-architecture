# Video Ingestion and Processing Pipeline on AWS

A reference design for receiving video uploads, processing them with serverless workflows, saving their metadata and notifying an administrator when processing finishes.

> **Status: design, with starter Terraform.** The Terraform currently creates only the S3 upload bucket and the SNS topic. The rest of the pipeline is designed but not built.

## Architecture

![Video ingestion architecture](Video%20Streaming%20Company.png)

1. Producers upload videos to an S3 bucket.
2. The upload starts a state machine.
3. The state machine runs Lambda functions that validate each file, extract its metadata and enrich it.
4. Processed files go to an output bucket.
5. Metadata is saved to Amazon Aurora in private subnets.
6. Amazon SNS notifies the administrator when the run finishes.

## What is built

| Component | Status |
|---|---|
| S3 upload bucket | In Terraform |
| SNS notification topic | In Terraform |
| State machine and Lambda functions | Design only |
| Output bucket | Design only |
| VPC, private subnets and Aurora | Design only |
| IAM roles and bucket policies | Design only |

## Design choices

- **Event-driven:** uploads start the work, so nothing runs while idle except the database.
- **Private database:** Aurora sits in private subnets and is reached through a VPC endpoint.
- **Least privilege:** upload and processing roles are kept separate.
- **Managed workflow:** a state machine handles the order of steps and retries.

## Deploy the starter Terraform

You need Terraform 1.5 or later and AWS credentials. S3 bucket names are shared across all AWS customers, so choose a unique `project_name`.

```bash
cd terraform
terraform init
terraform apply -var="project_name=your-unique-name"
```

The default region is `eu-west-2`. To remove everything, run `terraform destroy` with the same `project_name`.

## Next steps

- Build the state machine and Lambda functions
- Add the VPC, Aurora database and IAM roles
- Add dead-letter queues, alarms and structured logs
- Add storage lifecycle rules and budget alerts
- Add secure video playback with signed URLs

## Author

Mohammed Bakare, Solutions Architect  
LinkedIn: https://www.linkedin.com/in/mohammed-bakare-94a655288
