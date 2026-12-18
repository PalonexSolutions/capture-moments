# CaptureMoments

**A photographer discovery, availability, and booking platform.** CaptureMoments helps clients find photographers, compare portfolios, check availability, and reserve sessions. Photographers manage profiles and schedules, while administrators oversee the marketplace.

> Current delivery target: a polished, fully working local application with AWS-ready integrations. AWS hosting/provisioning is intentionally out of scope for this phase.

## Technology
- Python 3.12+, Flask, Jinja, responsive CSS, vanilla JavaScript
- Amazon DynamoDB through `boto3` (DynamoDB Local for local development)
- Amazon SNS through `boto3` (console adapter for local development)
- IAM least-privilege policy examples
- Structured Python logging designed for later CloudWatch shipping
- pytest, moto, Gunicorn

## Quick start

Prerequisites: Python 3.12+ and Docker Desktop with Docker Compose.

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure local environment
copy .env.example .env   # Windows PowerShell
# cp .env.example .env   # macOS/Linux

# 4. Start local DynamoDB
 docker compose up -d dynamodb-local

# 5. Initialize local tables and seed demo data
flask --app run.py init-db
flask --app run.py seed-demo

# 6. Run the app
flask --app run.py run --debug
```

Open `http://127.0.0.1:5000`.

The exact commands and demo credentials will be finalized as implementation lands. Never use demo credentials in a deployed environment.

## AWS integration modes

| Capability | Local development | Future AWS mode |
|---|---|---|
| Database | DynamoDB Local | Amazon DynamoDB |
| Email notifications | Console/log adapter | Amazon SNS email topic |
| Permissions | Local development config | EC2 instance role with least privilege |
| Monitoring | Structured console/file logs | CloudWatch Logs and metrics |
| Hosting | Local Flask server | EC2 + Gunicorn + Nginx (not provisioned now) |

Switching to AWS should require configuration and infrastructure setup, not rewriting application logic. Do not commit AWS credentials. Prefer an EC2 instance role when deployment is approved.

## Project documentation
- `docs/PRODUCT_REQUIREMENTS.md` — scope and acceptance criteria
- `docs/ARCHITECTURE.md` — components, data model, and request flows
- `docs/IMPLEMENTATION_PLAN.md` — milestone checklist
- `infra/iam-policy.example.json` — least-privilege policy template (replace placeholders before use)

## Development commands

```bash
pytest
```

Additional lint/format commands will be documented when their tools are added.

## Security
- Copy `.env.example` to `.env` and use a unique local secret.
- `.env` is ignored by Git.
- Passwords are hashed; authorization is enforced server-side.
- CSRF protection is enabled for state-changing forms.
- AWS credentials must never be committed or embedded in source code.

## Status
Initial repository instructions and product specification are established. See `docs/IMPLEMENTATION_PLAN.md` for delivery status.
