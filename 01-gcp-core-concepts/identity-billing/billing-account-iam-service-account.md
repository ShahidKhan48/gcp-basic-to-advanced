# Identity & Billing - Billing Account, IAM & Service Account

## 💳 Billing Account

### What is a Billing Account?
- **Definition**: Payment method and billing configuration for GCP resources
- **Purpose**: Track and pay for GCP usage across projects
- **Types**: Self-serve (credit card) and Invoiced (enterprise)
- **Scope**: Can be linked to multiple projects

### Billing Account Features
- **Payment Methods**: Credit cards, bank transfers, invoicing
- **Billing Profiles**: Manage payment information
- **Cost Management**: Budgets, alerts, and cost analysis
- **Tax Management**: Handle tax requirements by region

### Billing Account Management
```bash
# List billing accounts
gcloud billing accounts list

# Get billing account details
gcloud billing accounts describe BILLING_ACCOUNT_ID

# Link project to billing account
gcloud billing projects link PROJECT_ID \
    --billing-account=BILLING_ACCOUNT_ID

# Check project billing status
gcloud billing projects describe PROJECT_ID
```

### Billing Roles
```bash
# Grant billing admin role
gcloud organizations add-iam-policy-binding ORGANIZATION_ID \
    --member="user:finance@company.com" \
    --role="roles/billing.admin"

# Grant billing user role (can link projects)
gcloud organizations add-iam-policy-binding ORGANIZATION_ID \
    --member="user:developer@company.com" \
    --role="roles/billing.user"
```

### Cost Management
- **Budgets**: Set spending limits and alerts
- **Cost Breakdown**: Analyze costs by service, project, region
- **Committed Use Discounts**: Long-term usage discounts
- **Sustained Use Discounts**: Automatic discounts for sustained usage

## 👤 IAM (Identity and Access Management)

### What is GCP IAM?
- **Definition**: Identity and access management system for GCP
- **Purpose**: Control who can access what resources
- **Components**: Identities, roles, policies, conditions
- **Principle**: Least privilege access

### IAM Components

#### Identities (Who)
- **Google Account**: Individual user accounts
- **Service Account**: Application/service identities
- **Google Group**: Collection of users
- **G Suite Domain**: All users in organization domain
- **Cloud Identity Domain**: Identity management without G Suite

#### Resources (What)
- **Organization**: Top-level resource
- **Folder**: Grouping of projects
- **Project**: Container for resources
- **Individual Resources**: VMs, buckets, etc.

#### Roles (Permissions)
```
Role Types:
├── Primitive Roles (Basic)
│   ├── Owner (Full access)
│   ├── Editor (Modify access)
│   └── Viewer (Read-only access)
├── Predefined Roles (Service-specific)
│   ├── Compute Admin
│   ├── Storage Admin
│   └── BigQuery User
└── Custom Roles (User-defined)
    └── Tailored permissions
```

### IAM Policy Structure
```yaml
# Example IAM policy
bindings:
- members:
  - user:alice@company.com
  - group:developers@company.com
  role: roles/compute.instanceAdmin
- members:
  - serviceAccount:my-app@project.iam.gserviceaccount.com
  role: roles/storage.objectViewer
  condition:
    title: "Time-based access"
    description: "Only during business hours"
    expression: "request.time.getHours() >= 9 && request.time.getHours() <= 17"
```

### IAM Management
```bash
# View project IAM policy
gcloud projects get-iam-policy PROJECT_ID

# Add IAM policy binding
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="user:developer@company.com" \
    --role="roles/compute.instanceAdmin"

# Remove IAM policy binding
gcloud projects remove-iam-policy-binding PROJECT_ID \
    --member="user:developer@company.com" \
    --role="roles/compute.instanceAdmin"

# Set IAM policy from file
gcloud projects set-iam-policy PROJECT_ID policy.yaml
```

### Custom Roles
```bash
# Create custom role
gcloud iam roles create myCustomRole \
    --project=PROJECT_ID \
    --title="My Custom Role" \
    --description="Custom role for specific permissions" \
    --permissions="compute.instances.list,compute.instances.get"

# Update custom role
gcloud iam roles update myCustomRole \
    --project=PROJECT_ID \
    --add-permissions="compute.instances.start"
```

## 🤖 Service Accounts

### What are Service Accounts?
- **Definition**: Special type of account for applications and services
- **Purpose**: Authenticate applications to GCP services
- **Types**: User-managed and Google-managed
- **Authentication**: JSON key files or metadata service

### Service Account Features
- **Email Format**: service-account-name@project-id.iam.gserviceaccount.com
- **Keys**: JSON or P12 key files for authentication
- **Impersonation**: Users can impersonate service accounts
- **Workload Identity**: Kubernetes integration

### Service Account Management
```bash
# Create service account
gcloud iam service-accounts create my-service-account \
    --display-name="My Service Account" \
    --description="Service account for my application"

# List service accounts
gcloud iam service-accounts list

# Generate key file
gcloud iam service-accounts keys create key.json \
    --iam-account=my-service-account@PROJECT_ID.iam.gserviceaccount.com

# Grant role to service account
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:my-service-account@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/storage.objectViewer"
```

### Service Account Best Practices
- **Minimal Permissions**: Grant only necessary permissions
- **Key Rotation**: Regularly rotate service account keys
- **Key Security**: Secure storage of key files
- **Monitoring**: Monitor service account usage

### Workload Identity (GKE Integration)
```bash
# Enable Workload Identity on cluster
gcloud container clusters update CLUSTER_NAME \
    --workload-pool=PROJECT_ID.svc.id.goog

# Create Kubernetes service account
kubectl create serviceaccount KSA_NAME

# Bind Kubernetes SA to Google SA
gcloud iam service-accounts add-iam-policy-binding \
    --role roles/iam.workloadIdentityUser \
    --member "serviceAccount:PROJECT_ID.svc.id.goog[NAMESPACE/KSA_NAME]" \
    GSA_NAME@PROJECT_ID.iam.gserviceaccount.com

# Annotate Kubernetes service account
kubectl annotate serviceaccount KSA_NAME \
    iam.gke.io/gcp-service-account=GSA_NAME@PROJECT_ID.iam.gserviceaccount.com
```

## 🔐 Security Best Practices

### IAM Security
- **Principle of Least Privilege**: Grant minimal necessary permissions
- **Regular Audits**: Review and audit IAM policies regularly
- **Conditional Access**: Use IAM conditions for additional security
- **Group Management**: Use groups instead of individual user assignments

### Service Account Security
- **Key Management**: Secure storage and rotation of keys
- **Impersonation**: Use service account impersonation instead of keys
- **Monitoring**: Monitor service account activities
- **Cleanup**: Remove unused service accounts and keys

### Billing Security
- **Budget Alerts**: Set up budget alerts to prevent overspending
- **Billing Permissions**: Limit billing account access
- **Cost Monitoring**: Regular monitoring of costs and usage
- **Resource Quotas**: Set quotas to prevent resource abuse

## 📊 Monitoring and Auditing

### IAM Monitoring
```bash
# View IAM policy analytics
gcloud logging read "protoPayload.serviceName=iam.googleapis.com" \
    --limit=50 \
    --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName)"

# Check service account key usage
gcloud iam service-accounts keys list \
    --iam-account=SERVICE_ACCOUNT_EMAIL \
    --managed-by=user
```

### Billing Monitoring
- **Cost Reports**: Analyze spending patterns
- **Budget Alerts**: Set up proactive cost alerts
- **Usage Reports**: Monitor resource usage
- **Anomaly Detection**: Detect unusual spending patterns

### Security Monitoring
- **Cloud Audit Logs**: Monitor IAM changes
- **Security Command Center**: Centralized security insights
- **Access Transparency**: Logs of Google access to your data
- **VPC Flow Logs**: Network traffic monitoring

## 🎯 Integration Examples

### Application Authentication
```python
# Python example using service account
from google.cloud import storage
from google.oauth2 import service_account

# Authenticate using service account key
credentials = service_account.Credentials.from_service_account_file(
    'path/to/service-account-key.json'
)

# Create client with credentials
client = storage.Client(credentials=credentials)

# Use the client
buckets = client.list_buckets()
```

### Terraform Integration
```hcl
# Terraform service account creation
resource "google_service_account" "default" {
  account_id   = "my-service-account"
  display_name = "My Service Account"
  description  = "Service account for application"
}

resource "google_project_iam_binding" "default" {
  project = var.project_id
  role    = "roles/storage.objectViewer"

  members = [
    "serviceAccount:${google_service_account.default.email}",
  ]
}
```

### CI/CD Integration
```yaml
# GitHub Actions example
- name: Authenticate to Google Cloud
  uses: google-github-actions/auth@v1
  with:
    credentials_json: ${{ secrets.GCP_SA_KEY }}

- name: Set up Cloud SDK
  uses: google-github-actions/setup-gcloud@v1

- name: Deploy to GCP
  run: |
    gcloud compute instances create my-instance \
      --zone=us-central1-a \
      --machine-type=e2-medium
```