# Task 01 — Architecture for a Small Web App

This folder contains a complete cloud architecture design and monthly cost estimate for a simple web application hosted on **AWS (`us-east-1`)**.

## What Is Included

- [`architecture.md`](architecture.md) — Complete architecture document containing:
  - Baseline workload assumptions (5,000 MAU, 1.5M API requests/month, 50 GB CDN egress)
  - Component diagram (Mermaid + linked visual diagram)
  - Service selection rationale and rejected alternatives
  - Detailed monthly cost table (both Net with Always-Free tiers and Full Infrastructure List Price)
  - 5× scaling sensitivity analysis
- [`architecture-diagram.png`](architecture-diagram.png) & [`architecture-diagram.svg`](architecture-diagram.svg) — Visual component diagram naming every service, network boundary, and request flow.
- [`cost-estimate.csv`](cost-estimate.csv) — Spreadsheet-ready cost breakdown table (imports directly into Google Sheets or Excel).

## What I Did & Key Decisions Made

1. **Defined concrete baseline traffic first (`5,000 MAU`, `1.5M API req/mo`):** Pricing a cloud app without traffic assumptions produces arbitrary guesses, so I anchored every row in the cost table to explicit request, storage, and egress numbers.
2. **Chose a Serverless 3-Tier Stack over Containers/VMs (`S3 + CloudFront + HTTP API + Lambda + DynamoDB`):**
   - For a small web application, always-on compute (EC2 or ECS Fargate behind an ALB) adds ~$25–$50/month in fixed idle charges plus OS/container maintenance.
   - **Avoided AWS App Runner:** AWS closed App Runner to new customers on April 30, 2026, making it unsuitable for a greenfield design.
   - **Avoided RDS + Lambda inside a VPC:** Putting Lambda into a private VPC to reach Amazon RDS requires a NAT Gateway (~$32.85/month fixed) if Lambda needs internet/AWS API access, which dwarfs the entire rest of the small app's bill. Using DynamoDB over IAM-authenticated HTTPS avoids VPC/NAT complexity altogether.
3. **Separated Perpetual Free Tiers from 12-Month Promos:** Rather than reporting an unrealistic "$0/month" bill using temporary 12-month new-account discounts, the estimate uses steady-state post-year-1 pricing and reports both **Net Cost (`$5.65/month`)** and **Infrastructure List Cost (`$16.30/month`)**.
4. **Included a 5× Growth Check (`25,000 MAU`):** Modeling growth showed that authentication (Cognito MAUs past the 10,000 free limit) and CloudWatch log ingestion—not compute—become the primary cost drivers as the app scales.

## How to Submit to Google Drive

1. Upload [`architecture.md`](architecture.md) (or copy/paste its contents into a new **Google Doc**), insert [`architecture-diagram.png`](architecture-diagram.png) in Section 2, and optionally import [`cost-estimate.csv`](cost-estimate.csv) into **Google Sheets**.
2. Place the files in a shared Google Drive folder (or share the Google Doc directly).
3. Click **Share** -> **General access** -> **Anyone with the link (Viewer)**, then copy and submit the link.
