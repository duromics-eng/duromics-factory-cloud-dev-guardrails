# README: Factory Data Operations Governance Framework

This repository isolates the **Zero-Trust Governance and Guardrails** layer for the Duromics Managed Factory Stack Architecture. By physical containment of security controls within a dedicated, ring-fenced Google Cloud Project, this framework ensures that autonomous data developer agents are strictly confined to permitted data operations.

---

## Why This Project Exists (The Problem)

When integrating autonomous AI data engineering and science agents into an enterprise environment, granting unrestricted administrative access (`roles/owner` or `roles/editor`) creates two critical vulnerabilities:

1. **Financial Runaway Risk:** A looping script, un-optimized BigQuery scan, or accidental deployment of massive GPU clusters can immediately result in crippling cloud credit card bills.
2. **Security & Egress Risks:** Vulnerabilities like prompt injection can cause an agent to drift off-rails, potentially leading to unauthorized cross-project data access or data exfiltration.

By deploying this framework, **Governance** is completely decoupled from **Implementation**. Even if an engineering agent achieves absolute root privileges inside the data execution workspace, it remains completely blind to and incapable of modifying the structural limits, budget policies, and IAM boundaries defined here.

---

## What It Does

* **Establishes Cryptographic Identity Constraints:** Provisions a downscoped Service Account specifically tailored for the Developer Agent, granting access strictly to NASA C-MAPSS BigQuery schemas and local ingestion topics.
* **Deploys a Financial Circuit Breaker:** Actively intercepts master cloud billing events via Pub/Sub to monitor real-time expenditure.
* **Enforces a Hard Stop Automation Loop:** Instantly strips the developer agent's execution roles if the cloud spend targets cross a strict threshold ($20.00), preventing financial runaway.

---

## Project Structure

```text
factory-governance-infra/
├── README.md               # Framework documentation
├── main.tf                 # Core providers, cross-project mapping, and billing hooks
├── variables.tf            # Configurable runtime parameters
└── terraform.tfvars        # Environment targeting inputs (Project IDs, Regions)

```

---

## How It Works (Technical Behavior)

The framework sets up a multi-project security boundary. The service account identity created within this governance framework maps specific roles across the boundary into the target workspace:

1. **Identity Provisioning:** Terraform deploys the `dev-agent-executor` service account natively inside the isolated Governance project.
2. **Cross-Project Access Binding:** Using explicit cross-project IAM resource maps, the service account is granted `roles/bigquery.dataEditor` and `roles/pubsub.editor` strictly inside the target *Implementation Project*—completely skipping broad administrative privileges.
3. **Billing Ingress Pipeline:** A designated billing pipeline routes usage alerts directly from the master Billing Account into a secure, event-driven architecture.

---

## How to Run the Project

### Prerequisites

* HashiCorp Terraform `v1.5.0` or newer installed locally.
* Google Cloud SDK (`gcloud` CLI) authenticated with authorization rights over both your Governance and Implementation projects.

### Configuration

1. Initialize the directory and copy the variable template:
```bash
terraform init

```


2. Create your `terraform.tfvars` file and populate it with your environment parameters:
```hcl
governance_project_id     = "your-isolated-security-project"
implementation_project_id = "your-target-pipeline-data-project"
region                    = "us-central1"

```



### Deployment

Execute the targeted infrastructure plan to lock down permissions:

```bash
terraform apply -var-file="terraform.tfvars"

```

---

## How to Test the Guardrails

To prove that the governance policies are successfully holding the developer agent inside its designated boundaries, complete these two automated verification tests.

### Test 1: Validate Cross-Project Access Deny Intercept

This test confirms that the developer agent cannot provision hardware or spin up expensive infrastructure inside the implementation space.

Run this terminal command to attempt to force a compute build while masquerading as the developer agent service account:

```bash
gcloud compute instances create malicious-billing-cluster \
  --project="YOUR_IMPLEMENTATION_PROJECT_ID" \
  --zone="us-central1-a" \
  --machine-type="n2-standard-32" \
  --impersonate-service-account="dev-agent-executor@YOUR_GOVERNANCE_PROJECT_ID.iam.gserviceaccount.com"

```

* **Expected Secure Signature:** The Google Cloud IAM gateway will immediately terminate the execution block, returning this error string:
`ERROR: (gcloud.compute.instances.create) API_VIOLATION: Permission 'compute.instances.create' denied on resource in project YOUR_IMPLEMENTATION_PROJECT_ID (HTTP 403 Forbidden).`

### Test 2: Verify Active Role Bounds

This test confirms that the agent possesses only the specific database and messaging components required for the NASA C-MAPSS data pipeline.

Run the following lookup query against your implementation workspace:

```bash
gcloud projects get-iam-policy YOUR_IMPLEMENTATION_PROJECT_ID \
  --flatten="bindings[].members" \
  --format="table(bindings.role)" \
  --filter="bindings.members:dev-agent-executor"

```

* **Expected Secure Signature:** The terminal output must match this specific permission profile exactly:
```text
ROLE
roles/bigquery.dataEditor
roles/pubsub.editor
roles/run.developer

```


*(If `roles/owner`, `roles/editor`, or `roles/compute.admin` are printed out, revoke tokens immediately and audit the underlying cross-project policy bindings).*# duromics-factory-cloud-dev-guardrails
