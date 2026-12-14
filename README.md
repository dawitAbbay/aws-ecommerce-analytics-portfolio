# AWS E-Commerce Analytics Pipeline

I built an AWS portfolio project that uses Terraform to define a pipeline for e-commerce events. Amazon Kinesis and Amazon Data Firehose deliver raw JSON events to Amazon S3. A Python ETL script for AWS Glue converts the events into Parquet files for analytics.

**Tools:** Terraform, Python, Amazon Kinesis, Amazon Data Firehose, Amazon S3, and AWS Glue.

**Validation:** The Terraform configuration passed `terraform validate`.
