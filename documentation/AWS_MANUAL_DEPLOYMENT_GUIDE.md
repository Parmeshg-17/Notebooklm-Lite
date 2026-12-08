# NotebookLM Lite — Complete Manual AWS Deployment Guide (AWS Console)

> **No Terraform Required!**  
> This guide walks you step-by-step through creating the entire **NotebookLM Lite** cloud architecture **by hand** using the **AWS Management Console** (plus a few copy-paste commands to push your Docker image and React build).

---

## 📋 Before You Start

### Target Architecture & Estimated Cost
- **Recommended AWS Region:** `ap-southeast-2` (Sydney) or `ap-south-1` (Mumbai) — *use the same region for every step below!*
- **Estimated Monthly Cost (~$28–$30/month):**
  - **Amazon RDS PostgreSQL (`db.t4g.micro`):** ~$13–$15/mo (Free Tier eligible for 750 hrs/mo in year 1)
  - **AWS ECS Fargate (0.5 vCPU, 1 GB RAM, 1 task):** ~$12–$15/mo
  - **Application Load Balancer (ALB):** ~$16/mo (Free Tier eligible in year 1) or ~$0.0225/hr
  - **Amazon S3 + CloudFront + ECR + Secrets Manager:** ~$1–$2/mo
  - **NAT Gateway:** **Skipped ($0/mo)** — ECS tasks run with a Public IP inside public subnets (protected by Security Groups) to save ~$39/mo.

### Credentials You Will Need Ready
1. **Google Gemini API Key** (`GOOGLE_API_KEY`)
2. **Qdrant Cloud URL** (`QDRANT_URL`, e.g. `https://<cluster-id>.aws.cloud.qdrant.io:6333`) & **Qdrant API Key** (`QDRANT_API_KEY`)
3. **AWS CLI & Docker Desktop** installed locally (only needed in Steps 7 & 10 to push your Docker image and frontend files).

---

## Step 1: Create the VPC & Networking

Open the **VPC** service in the AWS Console (make sure your target region is selected at the top-right).

### 1.1 Create VPC
1. Go to **Your VPCs** → **Create VPC**.
2. Choose **VPC only**.
3. **Name tag:** `notebooklm-vpc-production`
4. **IPv4 CIDR block:** `10.0.0.0/16`
5. Click **Create VPC**.
6. Select the newly created VPC → **Actions** → **Edit VPC settings**:
   - Check **Enable DNS resolution**
   - Check **Enable DNS hostnames**
   - Click **Save**.

### 1.2 Create 4 Subnets (2 Public + 2 Private across 2 Availability Zones)
Go to **Subnets** → **Create subnet** (select `notebooklm-vpc-production`) and create all four:

| Subnet Name | Availability Zone | IPv4 CIDR Block | Purpose |
| :--- | :--- | :--- | :--- |
| `notebooklm-public-subnet-1-production` | AZ `a` (e.g. `ap-southeast-2a`) | `10.0.1.0/24` | ALB & ECS Tasks |
| `notebooklm-public-subnet-2-production` | AZ `b` (e.g. `ap-southeast-2b`) | `10.0.2.0/24` | ALB & ECS Tasks |
| `notebooklm-private-subnet-1-production` | AZ `a` (e.g. `ap-southeast-2a`) | `10.0.10.0/24` | RDS PostgreSQL |
| `notebooklm-private-subnet-2-production` | AZ `b` (e.g. `ap-southeast-2b`) | `10.0.11.0/24` | RDS PostgreSQL |

For **both Public Subnets**, select each → **Actions** → **Edit subnet settings** → check **Enable auto-assign public IPv4 address** → **Save**.

### 1.3 Create & Attach Internet Gateway (IGW)
1. Go to **Internet gateways** → **Create internet gateway**.
2. **Name tag:** `notebooklm-igw-production` → **Create internet gateway**.
3. Click **Actions** → **Attach to VPC** → select `notebooklm-vpc-production` → **Attach internet gateway**.

### 1.4 Configure Route Tables
1. Go to **Route tables** → **Create route table**:
   - **Name:** `notebooklm-public-rt-production`
   - **VPC:** `notebooklm-vpc-production`
   - Click **Create route table**.
2. Open `notebooklm-public-rt-production` → **Routes** tab → **Edit routes** → **Add route**:
   - **Destination:** `0.0.0.0/0`
   - **Target:** Internet Gateway → select `notebooklm-igw-production`
   - Click **Save changes**.
3. Go to **Subnet associations** tab → **Edit subnet associations** → select `notebooklm-public-subnet-1-production` and `notebooklm-public-subnet-2-production` → **Save associations**.
4. *(Optional)* Create a second route table named `notebooklm-private-rt-production` (with no `0.0.0.0/0` route) and associate both private subnets with it.

---

## Step 2: Create Security Groups (Firewalls)

In **VPC** → **Security groups**, create 3 security groups inside `notebooklm-vpc-production`:

### 2.1 ALB Security Group (`notebooklm-alb-sg-production`)
- **Name:** `notebooklm-alb-sg-production`
- **Description:** `Public Application Load Balancer SG`
- **Inbound rules:**
  - `HTTP` (TCP `80`) from `0.0.0.0/0`
  - `HTTPS` (TCP `443`) from `0.0.0.0/0`
- **Outbound rules:** Allow all traffic (`0.0.0.0/0`)

### 2.2 ECS Backend Security Group (`notebooklm-ecs-task-sg-production`)
- **Name:** `notebooklm-ecs-task-sg-production`
- **Description:** `ECS Fargate backend task SG`
- **Inbound rules:**
  - `Custom TCP` port `8000` → Source: select **`notebooklm-alb-sg-production`** *(only ALB can reach your backend!)*
- **Outbound rules:** Allow all traffic (`0.0.0.0/0`) *(needed for Gemini API, Qdrant Cloud, S3, and ECR pulls)*

### 2.3 RDS PostgreSQL Security Group (`notebooklm-rds-sg-production`)
- **Name:** `notebooklm-rds-sg-production`
- **Description:** `Private RDS PostgreSQL SG`
- **Inbound rules:**
  - `PostgreSQL` (TCP `5432`) → Source: select **`notebooklm-ecs-task-sg-production`** *(only ECS tasks can reach your DB!)*
- **Outbound rules:** Allow all traffic (`0.0.0.0/0`)

---

## Step 3: Create Private S3 Buckets

Open the **S3** service in the AWS Console. *(S3 bucket names must be globally unique across all AWS accounts, so replace `<unique-suffix>` with e.g. your initials + random numbers like `pg1701`.)*

### 3.1 Document Storage Bucket (PDFs & Uploads)
1. Click **Create bucket**.
2. **Bucket name:** `notebooklm-documents-production-<unique-suffix>`
3. **Block Public Access:** Keep **Block all public access** checked (`ON`).
4. **Bucket Versioning:** **Enable**.
5. **Default encryption:** `Server-side encryption with Amazon S3 managed keys (SSE-S3)`.
6. Click **Create bucket**.

### 3.2 Frontend Static Website Bucket (React SPA)
1. Click **Create bucket**.
2. **Bucket name:** `notebooklm-frontend-production-<unique-suffix>`
3. **Block Public Access:** Keep **Block all public access** checked (`ON`) *(CloudFront will access it securely via OAC in Step 10)*.
4. **Default encryption:** `SSE-S3`.
5. Click **Create bucket**.

---

## Step 4: Create Amazon RDS PostgreSQL Database

Open the **RDS** service in the AWS Console.

### 4.1 Create DB Subnet Group
1. Go to **Subnet groups** → **Create DB subnet group**.
2. **Name:** `notebooklm-db-subnet-group-production`
3. **VPC:** `notebooklm-vpc-production`
4. **Availability Zones:** Select both AZs you used in Step 1.
5. **Subnets:** Select `notebooklm-private-subnet-1-production` and `notebooklm-private-subnet-2-production`.
6. Click **Create**.

### 4.2 Create PostgreSQL 16 Database
1. Go to **Databases** → **Create database**.
2. **Creation method:** `Standard create`
3. **Engine:** `PostgreSQL` (Version: `PostgreSQL 16.x`)
4. **Templates:** `Free tier` (or `Sandbox`)
5. **DB instance identifier:** `notebooklm-db-production`
6. **Master username:** `notebooklm_admin`
7. **Master password:** Generate a strong password (save it somewhere safe for Step 5!).
8. **Instance configuration:** `db.t4g.micro`
9. **Storage:** `20 GiB` `gp3` (Enable storage encryption)
10. **Connectivity:**
    - **VPC:** `notebooklm-vpc-production`
    - **DB subnet group:** `notebooklm-db-subnet-group-production`
    - **Public access:** **`No`**
    - **VPC security group:** Choose existing → select **`notebooklm-rds-sg-production`** (remove `default` SG)
11. **Additional configuration:**
    - **Initial database name:** `notebooklm`
    - **Backup retention period:** `1 day`
12. Click **Create database** (takes ~5–8 minutes). Once status is **Available**, copy its **Endpoint** (e.g., `notebooklm-db-production.xxxx.ap-southeast-2.rds.amazonaws.com`).

---

## Step 5: Store Credentials in AWS Secrets Manager

Open **Secrets Manager** in the AWS Console.

### 5.1 Database Secret
1. Click **Store a new secret** → **Other type of secret**.
2. Add a **Plaintext** JSON secret (replace `<PASSWORD>` and `<RDS_ENDPOINT>`):
   ```json
   {
     "database_url": "postgresql+asyncpg://notebooklm_admin:<PASSWORD>@<RDS_ENDPOINT>:5432/notebooklm"
   }
   ```
3. Click **Next** → **Secret name:** `notebooklm-db-credentials-production` → **Next** → **Store**.
4. Open the secret and copy its **Secret ARN** (you will need it in Step 9).

### 5.2 Application API Secret
1. Click **Store a new secret** → **Other type of secret**.
2. **Key/value pairs:**
   - `GOOGLE_API_KEY`: `<your-gemini-api-key>`
   - `QDRANT_API_KEY`: `<your-qdrant-api-key>`
3. Click **Next** → **Secret name:** `notebooklm-app-secrets-production` → **Next** → **Store**.
4. Open the secret and copy its **Secret ARN**.

---

## Step 6: Create IAM Roles for ECS

Open **IAM** → **Roles** in the AWS Console.

### 6.1 ECS Task Execution Role (Pulls ECR image & reads Secrets Manager)
1. Click **Create role** → **AWS service** → Use case: **Elastic Container Service** → **Elastic Container Service Task**.
2. Attach policy: **`AmazonECSTaskExecutionRolePolicy`**.
3. **Role name:** `notebooklm-ecs-task-execution-role-production` → **Create role**.
4. Open the role → **Add permissions** → **Create inline policy** → **JSON**:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "secretsmanager:GetSecretValue",
           "kms:Decrypt"
         ],
         "Resource": "*"
       }
     ]
   }
   ```
5. Name it `notebooklm-ecs-secrets-policy` → **Create policy**.

### 6.2 ECS Task Role (Allows FastAPI to read/write PDFs in S3)
1. Click **Create role** → **AWS service** → Use case: **Elastic Container Service** → **Elastic Container Service Task**.
2. Skip managed policies → **Next**.
3. **Role name:** `notebooklm-ecs-task-role-production` → **Create role**.
4. Open the role → **Add permissions** → **Create inline policy** → **JSON** (replace `<DOCUMENTS_BUCKET>`):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:GetObject",
           "s3:PutObject",
           "s3:DeleteObject",
           "s3:ListBucket"
         ],
         "Resource": [
           "arn:aws:s3:::<DOCUMENTS_BUCKET>",
           "arn:aws:s3:::<DOCUMENTS_BUCKET>/*"
         ]
       }
     ]
   }
   ```
5. Name it `notebooklm-ecs-s3-documents` → **Create policy**.

---

## Step 7: Create ECR Repository & Push Backend Docker Image

1. Open **Elastic Container Registry (ECR)** → **Repositories** → **Create repository**.
2. **Visibility:** `Private`
3. **Repository name:** `notebooklm-backend`
4. Enable **Scan on push** → **Create repository**.
5. Click on `notebooklm-backend` → click **View push commands** at the top-right and run them from your `backend/` folder:
   ```powershell
   # Example (replace <ACCOUNT_ID> and <REGION>):
   aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com
   docker build -t notebooklm-backend ./backend
   docker tag notebooklm-backend:latest <ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/notebooklm-backend:latest
   docker push <ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/notebooklm-backend:latest
   ```
6. Copy the **Image URI** (e.g., `<ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/notebooklm-backend:latest`).

---

## Step 8: Create Application Load Balancer (ALB) & Target Group

Open **EC2** → **Load Balancing** in the AWS Console.

### 8.1 Create Target Group
1. Go to **Target Groups** → **Create target group**.
2. **Target type:** **`IP addresses`** *(required for Fargate!)*
3. **Target group name:** `notebooklm-tg-production`
4. **Protocol / Port:** `HTTP` / `8000`
5. **VPC:** `notebooklm-vpc-production`
6. **Health checks:**
   - **Health check path:** `/api/v1/health`
   - **Interval:** `30` sec, **Timeout:** `5` sec, **Healthy threshold:** `2`, **Unhealthy threshold:** `3`
7. Click **Next** → **Create target group** *(do not register any manual IPs — ECS will do this automatically)*.

### 8.2 Create Application Load Balancer
1. Go to **Load Balancers** → **Create load balancer** → **Application Load Balancer**.
2. **Name:** `notebooklm-alb-production`
3. **Scheme:** `Internet-facing`
4. **VPC:** `notebooklm-vpc-production`
5. **Mappings (Subnets):** Select **`notebooklm-public-subnet-1-production`** and **`notebooklm-public-subnet-2-production`**.
6. **Security groups:** Select **`notebooklm-alb-sg-production`** (remove `default`).
7. **Listeners and routing:** `HTTP` port `80` → Forward to **`notebooklm-tg-production`**.
8. Click **Create load balancer**. Copy its **DNS name** (e.g. `notebooklm-alb-production-xxxx.ap-southeast-2.elb.amazonaws.com`).

---

## Step 9: Deploy Backend on Amazon ECS Fargate

Open **Elastic Container Service (ECS)** in the AWS Console.

### 9.1 Create ECS Cluster
1. Go to **Clusters** → **Create cluster**.
2. **Cluster name:** `notebooklm-cluster-production`
3. **Infrastructure:** `AWS Fargate (serverless)`
4. Enable **Container Insights** (optional) → **Create**.

### 9.2 Create Task Definition
1. Go to **Task definitions** → **Create new task definition**.
2. **Task definition family:** `notebooklm-backend`
3. **Launch type:** `AWS Fargate`
4. **CPU:** `0.5 vCPU` | **Memory:** `1 GB`
5. **Task role:** `notebooklm-ecs-task-role-production`
6. **Task execution role:** `notebooklm-ecs-task-execution-role-production`
7. **Container - 1:**
   - **Name:** `backend`
   - **Image URI:** `<your-ECR-image-URI>:latest`
   - **Container port:** `8000` (`TCP`, `HTTP`)
   - **Environment variables (Value type: `Value`):**
     | Key | Value |
     | :--- | :--- |
     | `ENVIRONMENT` | `production` |
     | `AWS_REGION` | `ap-southeast-2` |
     | `STORAGE_BACKEND` | `s3` |
     | `S3_BUCKET_NAME` | `<DOCUMENTS_BUCKET>` |
     | `QDRANT_URL` | `<your-qdrant-url>` |
     | `RATE_LIMIT_ENABLED` | `true` |
     | `SECURITY_HEADERS_ENABLED` | `true` |
     | `ALLOW_DEMO_FALLBACK` | `false` |
     | `DB_POOL_SIZE` | `10` |
   - **Secrets (Value type: `ValueFrom` using ARNs from Step 5):**
     | Key | ValueFrom |
     | :--- | :--- |
     | `DATABASE_URL` | `<DB_SECRET_ARN>:database_url::` |
     | `GOOGLE_API_KEY` | `<APP_SECRET_ARN>:GOOGLE_API_KEY::` |
     | `QDRANT_API_KEY` | `<APP_SECRET_ARN>:QDRANT_API_KEY::` |
   - **Logging:** Check **Use log collection** (`awslogs`, group `/ecs/notebooklm-backend-production`).
   - **HealthCheck:** Command: `CMD-SHELL, curl -f http://localhost:8000/api/v1/health || exit 1`
8. Click **Create**.

### 9.3 Create ECS Service
1. Open `notebooklm-cluster-production` → **Services** tab → **Create**.
2. **Compute options:** Launch type `FARGATE`
3. **Application type:** `Service` | **Family:** `notebooklm-backend` | **Service name:** `notebooklm-backend-service` | **Desired tasks:** `1`
4. **Networking:**
   - **VPC:** `notebooklm-vpc-production`
   - **Subnets:** Select **`notebooklm-public-subnet-1-production`** and **`notebooklm-public-subnet-2-production`**
   - **Security group:** **`notebooklm-ecs-task-sg-production`**
   - **Public IP:** **`Turned on`** *(required because we skipped NAT Gateway)*
5. **Load balancing:**
   - Select **Application Load Balancer** → **Use an existing load balancer** → `notebooklm-alb-production`
   - **Listener:** `80:HTTP` → **Target group:** `notebooklm-tg-production`
6. Click **Create**. Wait 2–3 minutes and verify your ALB health endpoint returns HTTP 200:
   ```bash
   curl http://<ALB_DNS_NAME>/api/v1/health
   ```

---

## Step 10: Deploy Frontend to S3 + CloudFront CDN

### 10.1 Build & Upload Frontend Locally
From `notebooklm-lite/`:
```powershell
npm install
# Ensure VITE_API_BASE_URL="" in .env.production so /api/* routes through CloudFront
npm run build
aws s3 sync dist/ s3://<FRONTEND_BUCKET>/ --delete --region ap-southeast-2
```

### 10.2 Create CloudFront Distribution
Open **CloudFront** → **Create distribution**.

1. **Origin 1 (S3 Frontend):**
   - **Origin domain:** Select `<FRONTEND_BUCKET>.s3.<region>.amazonaws.com`
   - **Origin access:** Select **Origin access control settings (recommended)** → click **Create new OAC** → **Create**.
   - *(Note the yellow banner after creation: you will copy the generated Bucket Policy into your S3 frontend bucket permissions!)*
2. **Default Cache Behavior:**
   - **Viewer protocol policy:** `Redirect HTTP to HTTPS`
   - **Allowed HTTP methods:** `GET, HEAD, OPTIONS`
3. **Default root object:** `index.html`
4. Click **Create distribution**.
5. **Apply S3 Bucket Policy:** Copy the policy shown in CloudFront (or from the S3 Origin edit screen) → go to **S3** → `<FRONTEND_BUCKET>` → **Permissions** → **Bucket policy** → Paste & **Save**.

### 10.3 Add Backend Origin & `/api/*` Routing to CloudFront
1. Open your CloudFront distribution → **Origins** tab → **Create origin**:
   - **Origin domain:** Paste your **ALB DNS name** (`notebooklm-alb-production-xxxx...elb.amazonaws.com`)
   - **Protocol:** `HTTP only` (`Port 80`)
   - Click **Create origin**.
2. Go to **Behaviors** tab → **Create behavior**:
   - **Path pattern:** `/api/*`
   - **Origin:** Select your **ALB Origin**
   - **Viewer protocol policy:** `Redirect HTTP to HTTPS`
   - **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`
   - **Cache key and origin requests:** Select **Legacy cache settings** (or custom policy):
     - Cache policy: `CachingDisabled` (Min/Default/Max TTL = `0`)
     - Origin request policy: `AllViewer` (forwards `Authorization`, `Host`, `Content-Type`, cookies, and query strings to FastAPI)
   - Click **Create behavior**.

### 10.4 Add SPA Fallback Error Pages (for React Router)
Go to **Error pages** tab → **Create custom error response** twice:
1. **HTTP Error Code `403`** → Customize error response: `Yes` → Response page path: `/index.html` → HTTP Response code: `200 OK`
2. **HTTP Error Code `404`** → Customize error response: `Yes` → Response page path: `/index.html` → HTTP Response code: `200 OK`

---

## Step 11: Verify & Clean Up (Teardown Checklist)

### Verify Production
1. Open `https://<your-cloudfront-domain>.cloudfront.net` in your browser.
2. Check backend health at `https://<your-cloudfront-domain>.cloudfront.net/api/v1/health`.

### How to Delete Everything Cleanly (Zero Ongoing AWS Bills)
If you ever want to shut down all AWS resources manually in the console, delete them in this **reverse order** to avoid dependency errors:
1. **CloudFront:** Disable the distribution → wait ~5 mins → Delete it.
2. **ECS:** Open cluster → Update service desired count to `0` → Delete service → Delete cluster.
3. **EC2 Load Balancing:** Delete `notebooklm-alb-production` → Delete `notebooklm-tg-production`.
4. **RDS:** Delete `notebooklm-db-production` (uncheck *Create final snapshot* if not needed) → wait until deleted → Delete `notebooklm-db-subnet-group-production`.
5. **S3:** Empty both buckets (`documents` and `frontend`) → Delete both buckets.
6. **ECR:** Delete `notebooklm-backend` repository.
7. **Secrets Manager:** Delete both secrets (schedule immediate deletion).
8. **IAM & Security Groups:** Delete the 2 IAM roles and 3 Security Groups.
9. **VPC:** Detach & delete `notebooklm-igw-production` → Delete subnets & route tables → Delete `notebooklm-vpc-production`.
