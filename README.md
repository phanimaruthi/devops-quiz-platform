# DevOps Quiz Platform

A 3-tier quiz application for practising DevOps topics (Docker, Kubernetes, Jenkins, Linux, AWS).
After each quiz you get a score and a review of every question you got wrong.

| Tier | Technology | Folder |
|------|------------|--------|
| Frontend | React, Tailwind CSS (served by nginx in production) | `frontend/` |
| Backend | Flask, SQLAlchemy, gunicorn | `backend/` |
| Database | PostgreSQL (SQLite for quick local runs) | – |

## Features
- 5 topics with ~370 questions, loaded from CSV files in `backend/questions-answers/`
- One question at a time, with a progress bar and question navigator
- Results page with score and a **mistakes review** (your answer vs the correct answer)
- Question manager page to add questions or bulk-upload a CSV

## Project structure
```
backend/
  app/            Flask app (models, routes)
  questions-answers/   CSV question banks
  init_db.py      creates tables and loads questions (safe to re-run)
  run.py          app entry point
  Dockerfile
frontend/
  src/            React components (Home, Quiz, QuestionManager, Navbar)
  nginx.conf      serves the build and proxies /api to the backend
```

## Run locally

Requirements: Python 3.11+, Node 20+.

### Backend
```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

# quick start with SQLite (no database server needed)
$env:DATABASE_URL = "sqlite:///local.db"
python init_db.py
python run.py
```
The API runs on http://localhost:8000. Check http://localhost:8000/api/topics.

To use PostgreSQL instead, set
`DATABASE_URL=postgresql://<user>:<password>@localhost:5432/devops_learning`.

### Frontend
```powershell
cd frontend
npm install
npm start
```
The app opens on http://localhost:3000 and calls the API at `http://localhost:8000/api`
(override with `REACT_APP_API_URL`, which is read at build time).

## API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/topics` | List topics |
| GET | `/api/quiz/<topic>` | Up to 10 random questions (answers are not included) |
| POST | `/api/quiz/submit` | Score a quiz and return a per-question review |
| GET/POST | `/api/quiz/questions` | List or add questions |
| POST | `/api/quiz/questions/bulk` | Bulk-add questions |

## Configuration

| Variable | Used by | Default |
|----------|---------|---------|
| `DATABASE_URL` | backend | `postgresql://postgres:postgres@db:5432/devops_learning` |
| `SECRET_KEY` | backend | `dev-secret-key` (change in production) |
| `ALLOWED_ORIGINS` | backend | all origins (comma-separated list to restrict) |
| `REACT_APP_API_URL` | frontend (build time) | `http://localhost:8000/api` |

## Adding questions
Add rows to a CSV in `backend/questions-answers/`
(`topic_slug,question_text,option1,option2,option3,option4,correct_answer`, where
`correct_answer` is 0–3), then run `python init_db.py` again. Existing questions are skipped.

## Deployment on AWS (EKS)

![Architecture](docs/architecture.png)

The app runs on Amazon EKS. Infrastructure is created with Terraform, images are built and
published by GitHub Actions, and a manual workflow deploys the Kubernetes manifests.

| Part | Where | What it does |
|------|-------|--------------|
| Terraform | `terraform/` | VPC (2 public + 2 private subnets, one NAT gateway), EKS cluster with a managed node group and the EBS CSI driver, and an IAM role GitHub Actions can assume |
| Kubernetes manifests | `k8s/` | Deployments and Services for the frontend, backend and Postgres, plus a 1 Gi volume claim for the database |
| CI | `.github/workflows/ci.yaml` | Lints (ruff, eslint, hadolint) and scans (gitleaks, trivy) in report-only mode. Builds each image once, scans it and, on a push to `main`, publishes that same image to Docker Hub tagged with the commit SHA (and `latest`) |
| CD | `.github/workflows/deploy.yaml` | Manual run: checks the images for the commit exist, logs in to AWS with OIDC (no stored keys), pins the manifests to that commit SHA, applies `k8s/` and waits for the rollout. Enter an older SHA in the `image_tag` box to roll back |

### Create the infrastructure
```powershell
cd terraform
$env:GITHUB_TOKEN = "<token that can write Actions secrets on this repo>"
terraform init
terraform plan
terraform apply
```
Terraform also stores the deploy role's ARN in the repository secret `AWS_ROLE_ARN`.
The repository also needs the secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

### Deploy the app
1. Let the **CI** workflow finish on `main` so the images for that commit are on Docker Hub.
2. In the GitHub **Actions** tab, run **Deploy** on the `main` branch.
3. The last step prints the frontend load balancer address; open it with `http://`.

### Clean up (the cluster bills by the hour)
```bash
kubectl delete -f k8s/     # removes the load balancer first
terraform destroy          # in the terraform/ folder
```

### Notes
- The nodes use `c7i-flex.large` because the AWS account is on the Free plan, which rejects other types such as `t3.medium`.
- The cluster's API endpoint is public so GitHub-hosted runners can reach it; access still requires IAM credentials and an EKS access entry.
- The database runs as a single pod on an EBS volume. This is fine for a learning project; use a managed database such as RDS for anything real.
