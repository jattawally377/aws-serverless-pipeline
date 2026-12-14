# Serverless data pipeline on AWS: LA traffic collisions and CrossRef publications

Module LDSCI7229 (Advanced Data Engineering), assessment 1, Northeastern University London, August 2026. Written report: `docs/LDSCI7229_AE1_report.pdf`.

## The question

How can a bounded batch dataset and an unbounded streaming source be ingested, cleaned and merged into one queryable store at low query cost?

## Data

- **Los Angeles traffic collisions:** 621,677 records in one CSV file, Los Angeles Open Data Portal (`data.lacity.org`), published under CC0. Not included.
- **CrossRef:** publication metadata pulled from the public CrossRef REST API (`api.crossref.org`). Licence: [TO CONFIRM].

## Architecture

The CSV is uploaded to Amazon S3; a Lambda function (`crossref_producer.py`) streams CrossRef records through Kinesis Data Firehose into S3. An AWS Glue job (`glue_raw_to_cleaned.py`) cleans, validates and merges both sources into partitioned Parquet. AWS Step Functions (`statemachine.json`) runs the Lambda function, the Glue crawler, the Glue job and Athena queries in order, with run metadata recorded in DynamoDB. Results were visualised in OpenSearch Dashboards. Queries are in `athena_queries.sql`.

## Results

From the scan volumes recorded in `athena_queries.sql`:

- The same aggregation scanned 118.11 MB against the raw CSV (query 7) and 753.70 KB against the cleaned Parquet (query 4), a 99.38 percent reduction (taking 1 MB as 1,024 KB).
- Restricting that aggregation to one partition cut the scan to 64.04 KB (query 5).

## Environment

AWS Academy Learner Lab, us-east-1, LabRole only, no custom IAM (Identity and Access Management) roles or VPC (virtual private cloud). The account ID and bucket names in the files belong to that temporary lab account. The CrossRef contact email is read from the `CONTACT_EMAIL` environment variable.

## How to run

1. Create an S3 bucket and replace the bucket name in `glue_raw_to_cleaned.py` and `statemachine.json`, and the Lambda ARN (Amazon Resource Name) in `statemachine.json`.
2. Deploy `crossref_producer.py` as a Lambda function with `CONTACT_EMAIL` set, and a Firehose stream writing to `raw/streaming/` in the bucket.
3. Create the Glue job from `glue_raw_to_cleaned.py` and a crawler over the cleaned folder.
4. Create the state machine from `statemachine.json` and run it; then run the queries in `athena_queries.sql`.
