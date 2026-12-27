# AWS Serverless CSV Data Processing Pipeline

## Project Overview
This project demonstrates a serverless data processing pipeline using AWS services. It automates CSV data ingestion, preprocessing, transformation, and data storage for analytics.

## AWS Services Used
- **Amazon S3:** Stores raw, processed, and final CSV data.
- **AWS Lambda:** Automatically preprocesses uploaded CSV files.
- **AWS Glue Crawler:** Discovers CSV schema and creates Data Catalog tables.
- **AWS Glue ETL:** Extracts, transforms, and loads CSV data.
- **AWS IAM:** Manages permissions between AWS services.
- **Amazon CloudWatch:** Monitors execution and logs.
- **Amazon QuickSight:** Creates dashboards and data visualizations.

## Architecture Workflow
1. Upload CSV files to the raw S3 bucket.
2. S3 event notification triggers AWS Lambda.
3. Lambda preprocesses and cleans CSV data.
4. Processed data is stored in another S3 bucket.
5. AWS Glue Crawler discovers the schema.
6. Glue Data Catalog stores table metadata.
7. AWS Glue ETL transforms the data.
8. Final processed data is stored in S3.
9. Amazon QuickSight visualizes the final dataset.

## Current Implementation
- Created S3 storage buckets.
- Created AWS Glue database: `csv_data_pipline_catalog`.
- Configured Glue Crawler: `ProcessedCSVDataCrawler`.
- Successfully discovered CSV data.
- Created Data Catalog table: `twy_csv_process_2`.
- Configured Glue Studio Data Catalog source.
- Working on the Glue ETL transformation and S3 target.

## Learning Outcomes
- Understanding serverless architecture.
- Working with S3 buckets and objects.
- Configuring IAM roles.
- Using AWS Glue Crawlers and Data Catalog.
- Building visual ETL pipelines.
- Understanding automated data processing.

## Future Enhancements
- Complete Lambda automation.
- Complete Glue ETL transformation.
- Configure final S3 data output.
- Build QuickSight dashboards.

## Author
Komal Verma

Aspiring AWS Cloud Engineer
