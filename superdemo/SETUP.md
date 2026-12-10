# Superdemo setup

Setup and local-development guide for the Superdemo. For an overview of what the app is, see [README.md](README.md). To optionally host the app on Cloud Run with Firebase authentication, see [DEPLOY.md](DEPLOY.md). For a presenter-facing walkthrough of each demo, see [GUIDE.md](GUIDE.md).

## Prerequisites

**Google Cloud:**
- A GCP project that you are Owner of with the compute.requireShieldedVm Org Policy disabled
- [Apigee X provisioned](https://docs.cloud.google.com/apigee/docs/api-platform/get-started/provisioning-intro). A [free evaluation org](https://docs.cloud.google.com/apigee/docs/api-platform/get-started/eval-orgs) works just fine, but be sure to configure your Apigee organization with external access enabled. See [this custom provisioning guide](https://github.com/apigeek3000/prep-apigee-eval) for a more in-depth walk-through.
- [Provision Apigee API hub](https://docs.cloud.google.com/apigee/docs/apihub/provision) in the same region as `REGION` — used by the **MCP Server** demo to discover tool specs. Provisioning can take 30+ minutes, so start it first. Without it the apigee-mcp deploy fails with "API Hub instance is not provisioned for this project".
- Create your Model Armor template (see [`llm-security-v2/README.md`](../llm-security-v2/README.md)) — used by the **LLM Security v2** demo

**Used by the deploy scripts:** 
- [gcloud CLI](https://cloud.google.com/sdk/docs/install),
- [Terraform](https://developer.hashicorp.com/terraform/install) 1.5+
- [apigeecli](https://github.com/apigee/apigeecli) (auto-installed by the deploy script)

**Used by the app:** 
- Python 3.9+ with [`uv`](https://docs.astral.sh/uv/)
- Node.js 18+ with `npm`.

**Authenticate and set the active project:**
```bash
export GOOGLE_CLOUD_PROJECT=your-project-id
gcloud auth login
gcloud auth application-default login
gcloud config set project $GOOGLE_CLOUD_PROJECT
gcloud auth application-default set-quota-project $GOOGLE_CLOUD_PROJECT
```

## Demo setup (once)

1. Copy the [`superdemo/deploy/env.sh`](deploy/env.sh) file so that your personal values don't get checked into version control
```bash
cp ./superdemo/deploy/env.sh ./superdemo/deploy/secret.sh
```
2. Edit [`superdemo/deploy/secret.sh`](deploy/secret.sh) — fill in with your values
3. Source it:
```bash
source ./superdemo/deploy/secret.sh
```
4. Provision the project: APIs, service accounts, the `superdemo-config` secret, and the `superdemo` Firestore database (the access allowlist). Terraform reads its inputs from a gitignored `terraform.tfvars`; copy the example and set `project_id` and `region` to the same values as `PROJECT_ID` and `REGION` in `secret.sh`:
```bash
cp ./superdemo/terraform/terraform.tfvars.example ./superdemo/terraform/terraform.tfvars
terraform -chdir=superdemo/terraform init
terraform -chdir=superdemo/terraform apply
```
   The first apply pauses twice (`propagation_wait`, default 3 min each) so new APIs and IAM grants propagate before anything uses them; later applies don't wait.

   For the **LLM Semantic Cache** demo, set `enable_semantic_cache = true` in `terraform.tfvars` first. It adds a Vector Search index that takes ~20–30 min and is billed hourly; skip it and every other demo still deploys.

5. Deploy all demo proxies and store the resulting keys in the `superdemo-config` secret:
```bash
./superdemo/deploy/deploy-superdemo.sh
```

To tear everything down: `./superdemo/deploy/clean-superdemo.sh`, then `terraform -chdir=superdemo/terraform destroy`.

**Deployed before Terraform was added?** Import the existing resources (APIs, service accounts, role grants, the secret container, the Firestore database and, with `enable_semantic_cache`, the Vector Search index) once before `apply`. Resources that don't exist or are already in state are skipped, so it's safe to re-run:
```bash
./superdemo/terraform/import-existing.sh
terraform -chdir=superdemo/terraform apply
```
If you used the old `setup-semantic-cache-index.sh`, delete its index and endpoint (and the `ai-client` service account) before enabling the semantic cache in Terraform, or you'll be billed for two.

## Local dev

Two terminals, one each for the backend and frontend.

```bash
# Backend (http://localhost:8000)
cd superdemo/backend
uv sync
uv run uvicorn main:app --reload --port 8000

# Frontend (http://localhost:5173)
cd superdemo/frontend
npm install
npm run dev
```

Vite proxies `/api/*` to the backend, so the app uses same-origin requests
with no CORS setup. Open http://localhost:5173 and pick a demo from the sidebar
— **local dev runs without sign-in** (auth is off by default and only turns on
when deployed to Cloud Run). To exercise the real Firebase sign-in flow locally,
see [DEPLOY.md](DEPLOY.md) → *How the auth toggle works*.

The backend reads the access allowlist from the live Firestore database in
your project using your ADC credentials, so your account needs
`roles/datastore.user` (or broader, such as Editor) on the project. With auth
off you're treated as an admin, so the **Users** link in the top-right corner
opens that live allowlist. Edits there change who can sign in to the deployed
app too.

Backend API docs: FastAPI auto-generates interactive Swagger UI at
http://localhost:8000/docs and ReDoc at http://localhost:8000/redoc. The
raw OpenAPI schema is at http://localhost:8000/openapi.json.

For a presenter-facing walkthrough of each demo, see [GUIDE.md](GUIDE.md).

## Unit testing

Each part of the stack has its own test runner:

```bash
# Backend (pytest + respx for HTTP mocking)
cd superdemo/backend && uv run pytest

# Frontend (vitest — single pass, CI mode)
cd superdemo/frontend && npm test -- --run

# Deploy bash helpers
bash superdemo/deploy/lib.test.sh

# Terraform import script helpers
bash superdemo/terraform/import-existing.test.sh
```

## What's next?
- **[Cloud Run deploy guide → DEPLOY.md](DEPLOY.md)** — optionally host the app on Cloud Run with Firebase Google sign-in and an access allowlist.
- **[Presenter guide → GUIDE.md](GUIDE.md)** — a walkthrough of each demo: what to click, what to say, what the audience should notice.