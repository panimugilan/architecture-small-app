# Cloud Architecture & Monthly Cost Estimate — Simple Web Application

**Project:** Task 01 — Architecture for a Small App  
**Cloud Provider & Region:** Amazon Web Services (AWS) — `us-east-1` (N. Virginia)  
**Architecture Style:** Serverless 3-Tier Web Application  

---

## 1. Executive Summary & Workload Assumptions

This document defines a production-ready, low-maintenance cloud architecture for a simple modern web application (e.g., a lightweight SaaS task/bookmark web app with user login, a static React/Vite frontend, and a JSON REST API).

To keep pricing realistic and reproducible, all estimates are anchored to the following **baseline monthly workload**:

| Metric | Baseline Assumption |
| :--- | :--- |
| **Monthly Active Users (MAU)** | 5,000 users |
| **Frontend Page / Asset Loads** | 500,000 views/month (~2M HTTPS edge requests) |
| **CDN Data Transfer Out (Egress)** | 50 GB/month |
| **Static Frontend Storage** | 5 GB (HTML, JS bundles, CSS, images) |
| **Backend API Requests** | 1,500,000 requests/month (512 MB RAM, 150 ms avg duration on Arm64) |
| **Database Storage & Traffic** | 10 GB stored · 2,000,000 strongly consistent reads · 500,000 writes/month |
| **Observability** | 5 GB CloudWatch log ingestion + 30-day retention + 2 metric alarms |

**Estimated Monthly Cost:**
- **Net Monthly Cost (with AWS Perpetual Always-Free Tiers):** **`$5.65 / month`**
- **Infrastructure List Cost (excluding Always-Free compute/CDN/storage/alarm allowances):** **`$16.30 / month`** *(Cognito remains $0 under its perpetual 10,000 MAU free tier)*

---

## 2. Architecture Diagram

A high-resolution visual diagram is included alongside this document in [`architecture-diagram.png`](architecture-diagram.png) and [`architecture-diagram.svg`](architecture-diagram.svg). Below is the equivalent component-and-flow diagram in Mermaid:

```mermaid
flowchart LR
    User["Web Browser<br/>(React / SPA Client)"]

    subgraph AWS["AWS Cloud (us-east-1)"]
        subgraph Edge["Edge, DNS & TLS"]
            R53["Amazon Route 53<br/>DNS & Alias Records"]
            ACM["AWS Certificate Manager<br/>Free Public TLS Certs"]
            CF["Amazon CloudFront<br/>Global CDN + Shield Standard"]
        end

        subgraph FrontendAuth["Frontend & Identity"]
            S3["Amazon S3<br/>Private Static Bucket (OAC)"]
            Cognito["Amazon Cognito<br/>User Pool (OIDC / JWT)"]
        end

        subgraph Backend["Backend Compute"]
            APIGW["Amazon API Gateway<br/>HTTP API v2 + JWT Auth"]
            Lambda["AWS Lambda (Arm64)<br/>Stateless REST API (512 MB)"]
        end

        subgraph DataObs["Data & Observability"]
            DDB["Amazon DynamoDB<br/>On-Demand NoSQL (Multi-AZ)"]
            CW["Amazon CloudWatch<br/>Logs, Metrics & Alarms"]
        end

        IAM["AWS IAM (Least-Privilege Roles) & AWS Budgets (Billing Alerts)"]
    end

    User -. "1. DNS Lookup" .-> R53
    User -- "2. HTTPS (TLS 1.3)" --> CF
    ACM -. "TLS Cert" .-> CF
    CF -- "3. Static Assets (OAC)" --> S3
    CF -- "4. Login / Sign-Up (OIDC)" --> Cognito
    CF -- "5. /api/* + Bearer JWT" --> APIGW
    APIGW -. "Verify JWKS" .-> Cognito
    APIGW --> Lambda
    Lambda -- "6. Read / Write" --> DDB
    Lambda -. "7. Logs & Metrics" .-> CW
```

### Request Flow Summary
1. **DNS Resolution:** The user's browser resolves the custom domain via **Amazon Route 53** Alias records pointing to CloudFront.
2. **Edge & TLS:** Traffic hits **Amazon CloudFront**, which terminates HTTPS using a free auto-renewed certificate from **AWS Certificate Manager (ACM)** and provides baseline DDoS protection via AWS Shield Standard.
3. **Static Frontend:** Requests for `/`, `/assets/*`, and UI bundles are served from Edge cache or fetched privately from **Amazon S3** using Origin Access Control (OAC).
4. **Authentication:** Users sign up and log in via **Amazon Cognito**, receiving standard OIDC/JWT tokens.
5. **API Routing & Auth:** Calls to `/api/*` route through **Amazon API Gateway (HTTP API)**, which validates the JWT signature against Cognito before invoking the backend.
6. **Business Logic & Storage:** **AWS Lambda (Arm64/Graviton2)** executes stateless API handlers and reads/writes application data in **Amazon DynamoDB**.
7. **Monitoring & Governance:** **Amazon CloudWatch** captures structured logs, latency metrics, and error alarms, while **AWS IAM** enforces least-privilege permissions and **AWS Budgets** guards against unexpected spend.

---

## 3. Component Selection & Rationale

| Component | Role | Why This Service Was Chosen | Main Alternative Considered (and Why Rejected) |
| :--- | :--- | :--- | :--- |
| **Amazon Route 53** | Managed DNS | Integrates natively with CloudFront via free Alias records, has a 100% availability SLA, and costs only $0.50/zone/month. | External DNS providers (e.g., Cloudflare DNS) — slightly cheaper for queries, but Route 53 keeps DNS, ACM validation, and IAM auditing in one console. |
| **AWS Certificate Manager (ACM)** | Public SSL/TLS Certificates | Free ($0.00) for CloudFront/API Gateway certificates and handles automatic renewal with zero operational effort. | Self-managed Let's Encrypt certs — unnecessary cron/renewal maintenance for a small app. |
| **Amazon CloudFront** | Global CDN & Edge Security | Reduces latency worldwide, caches static files to cut S3 request costs, includes AWS Shield Standard, and provides 1 TB/month of free egress. | Serving directly from S3 website endpoint — lacks native HTTPS on custom domains and global edge caching. |
| **Amazon S3** | Static Frontend Hosting | 99.999999999% (11 nines) durability, pennies per GB, zero server patching, and stays private behind CloudFront OAC. | Hosting static assets on an EC2 Nginx server — adds OS patching, fixed compute cost (~$8–$15/mo), and single-point-of-failure risk. |
| **Amazon Cognito** | User Authentication | Managed sign-up, login, password reset, MFA, and JWT issuance; perpetual 10,000 MAU free tier eliminates auth cost at launch. | Building custom JWT auth + password hashing — high security risk and unnecessary engineering scope for a small app. |
| **Amazon API Gateway (HTTP API)** | API Front Door | 70%+ cheaper than REST API v1 ($1.00/M vs. $3.50/M), built-in JWT authorizer for Cognito, CORS handling, and request throttling. | Application Load Balancer (ALB) — costs ~$16.43/mo fixed base + LCU + public IPv4 fees even at zero traffic. |
| **AWS Lambda (Arm64)** | Backend API Compute | Scales to zero when idle, requires zero OS/container patching, runs ~20% cheaper on Graviton2/Arm64, and includes 1M requests + 400k GB-s free monthly. | **ECS Fargate / EC2** (always-on baseline cost) or **AWS App Runner** (closed to new customers as of April 30, 2026). |
| **Amazon DynamoDB (On-Demand)** | Primary Database | Multi-AZ replication out of the box, single-digit-ms reads, zero capacity planning, and no VPC/NAT Gateway required from Lambda. | **Amazon RDS PostgreSQL (`db.t4g.micro`)** — adds ~$14/mo minimum plus ~$32.85/mo if placed in a private subnet requiring a NAT Gateway for Lambda internet access. |
| **Amazon CloudWatch** | Logs, Metrics & Alarms | Zero-setup integration with API Gateway and Lambda; captures invocation errors, p95 latency, and 5xx alarms. | Self-hosted Grafana/Loki stack — costs more in compute and maintenance than $2.65/mo of managed CloudWatch logs. |
| **AWS IAM & Budgets** | Access Control & Cost Guardrails | Enforces least-privilege access (Lambda can only touch specific DynamoDB tables) and alerts via email if monthly spend exceeds $10 or $20. | Manual console checks — reactive rather than preventive. |

---

## 4. Monthly Cost Estimate (`us-east-1`)

All unit rates reflect standard on-demand pricing in **US East (N. Virginia / `us-east-1`)**.  
To give a transparent picture, the table reports both **Net Monthly Cost** (applying AWS's perpetual Always-Free allowances—not expiring 12-month promos) and **Full List Cost** (raw infrastructure price with zero free-tier deductions, aside from Cognito's perpetual 10k MAU tier).

| Service | Pricing Unit & Rate (`us-east-1`) | Monthly Usage Assumption | Net Cost (With Always Free) | List Cost (No Infra Free Tier) | Notes |
| :--- | :--- | :--- | ---: | ---: | :--- |
| **Amazon Route 53** | $0.50 / hosted zone + $0.40 / 1M std queries (Alias = $0) | 1 zone + 500,000 standard queries | **$0.70** | **$0.70** | Alias queries to CloudFront are free |
| **AWS Certificate Manager** | $0.00 for public certs on AWS resources | 1 wildcard/domain cert (`us-east-1`) | **$0.00** | **$0.00** | Auto-renews at no charge |
| **Amazon CloudFront** | $0.085 / GB egress + $0.01 / 10k HTTPS req *(1 TB & 10M req/mo Always Free)* | 50 GB egress + 2M HTTPS requests | **$0.00** | **$6.25** | Covered 100% by perpetual Always Free tier |
| **Amazon S3 (Standard)** | $0.023 / GB-mo + $0.004 / 10k GETs | 5 GB assets + 50,000 cache-miss GETs | **$0.14** | **$0.14** | $0.115 storage + $0.020 GETs |
| **Amazon Cognito (Essentials)** | $0.015 / MAU *(first 10,000 MAUs/mo Always Free)* | 5,000 MAUs | **$0.00** | **$0.00** | Perpetual 10k MAU free tier |
| **API Gateway (HTTP API)** | $1.00 / 1M requests | 1,500,000 API requests | **$1.50** | **$1.50** | Steady-state post-12-month rate ($0.50 in yr 1) |
| **AWS Lambda (Arm64, 512 MB)** | $0.20 / 1M req + $0.0000133334 / GB-s *(1M req & 400k GB-s Always Free)* | 1.5M invocations × 0.5 GB × 0.15s = 112,500 GB-s | **$0.10** | **$1.80** | Net: 0.5M billable req ($0.10); compute under 400k free |
| **Amazon DynamoDB (On-Demand)** | $0.25 / GB-mo *(25 GB Always Free)*; $0.125 / 1M RRU; $0.625 / 1M WRU | 10 GB storage + 2M strongly consistent reads + 0.5M writes | **$0.56** | **$3.06** | Net: $0.25 reads + $0.3125 writes ($0.00 storage) |
| **Amazon CloudWatch** | $0.50 / GB log ingest + $0.03 / GB storage + $0.10 / alarm *(10 alarms Always Free)* | 5 GB logs ingested/stored + 2 alarms | **$2.65** | **$2.85** | Logs account for ~47% of the net bill |
| **AWS IAM & Budgets** | $0.00 | Roles, policies, 2 budget alerts | **$0.00** | **$0.00** | Included with AWS account |
| **TOTAL MONTHLY ESTIMATE** | | | **$5.65 / mo** | **$16.30 / mo** | **~$67.80 / yr net** · **~$195.60 / yr list** |

*(For an importable spreadsheet version of this table, see [`cost-estimate.csv`](cost-estimate.csv).)*

---

## 5. Scaling & Cost Sensitivity

How does this architecture behave if the app grows **5×** (to **25,000 MAU**, **7.5M API requests/mo**, **250 GB CDN egress**, **30 GB DynamoDB**, and **25 GB CloudWatch logs**)?

| Scenario | Users / API Volume | Net Monthly Estimate | Key Cost Driver & Optimization |
| :--- | :--- | ---: | :--- |
| **Baseline (Launch / Small App)** | 5,000 MAU · 1.5M API req/mo | **$5.65 / mo** | CloudWatch logs ($2.65) + API Gateway ($1.50) |
| **5× Growth (Cognito Lite Tier)** | 25,000 MAU · 7.5M API req/mo | **~$112.70 / mo** | Cognito Lite over 10k MAU (`15k × $0.0055 = $82.50`) + CloudWatch logs ($13.25) |

**Two practical cost insights revealed by this model:**
1. **Authentication becomes the #1 bill above 10,000 MAUs:** Switching Cognito from *Essentials* ($0.015/MAU) to *Lite* ($0.0055/MAU) saves $142.50/month at 25,000 MAUs if passkeys/Managed Login are not required.
2. **Logging costs exceed compute costs at small scale:** Logging verbose `INFO`/debug payloads on every Lambda call makes CloudWatch ~47% of the baseline bill. Restricting production Lambda logs to `WARN`/`ERROR` plus sampled request summaries keeps logging costs low.

---

## 6. Operational Guardrails Included in Design

- **Security:** S3 bucket is completely private (accessible only via CloudFront OAC); all traffic uses TLS 1.3 via ACM; API routes validate Cognito JWTs at the gateway before invoking Lambda; DynamoDB encrypts data at rest with AWS KMS.
- **High Availability:** S3, CloudFront, API Gateway, Lambda, and DynamoDB are all natively multi-AZ/replicated services in `us-east-1`—there is no single VM or database instance to fail.
- **Cost Control:** AWS Budgets alerts at `$10` and `$20/month`, plus API Gateway throttling rules protect against accidental traffic spikes or abuse.
