# GCP Resource Hierarchy - Organization, Folder, Project & Resource

## 🏢 GCP Resource Hierarchy Overview

### What is Resource Hierarchy?
- **Definition**: Hierarchical structure for organizing and managing GCP resources
- **Purpose**: Provide structure for billing, access control, and resource management
- **Levels**: Organization → Folder → Project → Resource
- **Inheritance**: Policies and permissions flow down the hierarchy

## 🌐 Organization

### What is an Organization?
- **Definition**: Root node of the GCP resource hierarchy
- **Purpose**: Represents your company or organization
- **Requirements**: G Suite or Cloud Identity domain
- **Benefits**: Centralized billing, IAM, and resource management

### Organization Features
- **Domain Association**: Tied to your domain (e.g., company.com)
- **Organization Admin**: Super admin role for the organization
- **Billing Management**: Centralized billing across all projects
- **Policy Inheritance**: Organization-level policies apply to all resources

### Organization Setup
```bash
# Check organization
gcloud organizations list

# Get organization details
gcloud organizations describe ORGANIZATION_ID

# Set organization policy
gcloud resource-manager org-policies set-policy policy.yaml --organization=ORGANIZATION_ID
```

### Organization Policies
```yaml
# Example: Restrict VM external IP
constraint: constraints/compute.vmExternalIpAccess
booleanPolicy:
  enforced: true
```

## 📁 Folders

### What are Folders?
- **Definition**: Grouping mechanism for projects and other folders
- **Purpose**: Organize projects by department, team, or environment
- **Hierarchy**: Can contain projects and other folders
- **IAM**: Folder-level IAM policies

### Folder Use Cases
```
Organization: company.com
├── Production Folder
│   ├── Web App Project
│   └── Database Project
├── Development Folder
│   ├── Dev Project 1
│   └── Dev Project 2
└── Marketing Folder
    └── Analytics Project
```

### Folder Management
```bash
# Create folder
gcloud resource-manager folders create \
    --display-name="Production" \
    --organization=ORGANIZATION_ID

# List folders
gcloud resource-manager folders list --organization=ORGANIZATION_ID

# Move project to folder
gcloud projects move PROJECT_ID --folder=FOLDER_ID
```

### Folder IAM
```bash
# Grant folder-level access
gcloud resource-manager folders add-iam-policy-binding FOLDER_ID \
    --member="user:admin@company.com" \
    --role="roles/resourcemanager.folderAdmin"
```

## 📋 Projects

### What are Projects?
- **Definition**: Fundamental organizing entity for GCP resources
- **Purpose**: Container for resources, billing, and access control
- **Unique ID**: Globally unique project ID
- **Billing**: Each project linked to a billing account

### Project Components
- **Project ID**: Immutable, globally unique identifier
- **Project Name**: Human-readable display name (changeable)
- **Project Number**: Unique numeric identifier assigned by Google
- **Billing Account**: Associated billing account for charges

### Project Management
```bash
# Create project
gcloud projects create PROJECT_ID \
    --name="My Project" \
    --folder=FOLDER_ID

# List projects
gcloud projects list

# Get project details
gcloud projects describe PROJECT_ID

# Set current project
gcloud config set project PROJECT_ID
```

### Project IAM
```bash
# Grant project access
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="user:developer@company.com" \
    --role="roles/editor"

# View project IAM policy
gcloud projects get-iam-policy PROJECT_ID
```

### Project Lifecycle
1. **Creation**: Create project with unique ID
2. **Configuration**: Enable APIs, set up billing
3. **Development**: Deploy resources and applications
4. **Maintenance**: Monitor, update, manage resources
5. **Deletion**: Clean up and delete when no longer needed

## 🔧 Resources

### What are Resources?
- **Definition**: Individual GCP services and components
- **Examples**: VM instances, storage buckets, databases
- **Hierarchy**: Belong to projects
- **Management**: Managed through APIs, Console, or CLI

### Resource Types
```
Compute Resources:
├── Compute Engine VMs
├── GKE Clusters
├── Cloud Functions
└── Cloud Run Services

Storage Resources:
├── Cloud Storage Buckets
├── Persistent Disks
└── Cloud SQL Instances

Network Resources:
├── VPC Networks
├── Subnets
├── Load Balancers
└── Firewall Rules
```

### Resource Naming
- **Global Resources**: Unique across all GCP (e.g., bucket names)
- **Regional Resources**: Unique within region (e.g., regional disks)
- **Zonal Resources**: Unique within zone (e.g., VM instances)
- **Project Resources**: Unique within project

### Resource Management
```bash
# List resources in project
gcloud compute instances list
gcloud storage buckets list
gcloud sql instances list

# Resource naming examples
gcloud compute instances create my-vm \
    --zone=us-central1-a \
    --machine-type=e2-medium

gcloud storage buckets create gs://my-unique-bucket-name
```

## 🔄 Hierarchy Benefits

### Policy Inheritance
- **Top-Down**: Policies flow from organization to resources
- **Cumulative**: Lower-level policies add to higher-level ones
- **Cannot Override**: Lower levels cannot remove higher-level restrictions

### Billing Inheritance
- **Organization Billing**: Centralized billing management
- **Project Billing**: Individual project billing accounts
- **Cost Allocation**: Track costs by folder/project structure

### Access Control
- **Hierarchical IAM**: Permissions granted at any level
- **Principle of Least Privilege**: Grant minimal necessary access
- **Role Inheritance**: Roles granted at higher levels apply to lower levels

## 🎯 Best Practices

### Organization Structure
- Use folders to reflect organizational structure
- Separate production and non-production environments
- Group related projects together
- Plan hierarchy before creating resources

### Project Management
- Use descriptive project names and IDs
- Implement consistent naming conventions
- Link projects to appropriate billing accounts
- Regular cleanup of unused projects

### Resource Organization
- Group related resources in same project
- Use labels for additional organization
- Implement resource naming standards
- Monitor resource usage and costs

### Security and Compliance
- Apply organization policies for compliance
- Use folder-level IAM for department access
- Implement least privilege access
- Regular audit of permissions and policies

## 📊 Hierarchy Example

### Enterprise Structure
```
Organization: acme-corp.com
├── Production Folder
│   ├── Web Frontend Project
│   │   ├── GKE Cluster
│   │   ├── Load Balancer
│   │   └── Cloud Storage
│   └── Backend Services Project
│       ├── Cloud SQL
│       ├── Cloud Functions
│       └── Pub/Sub Topics
├── Development Folder
│   ├── Dev Environment Project
│   └── Testing Project
└── Shared Services Folder
    ├── Monitoring Project
    ├── Logging Project
    └── Security Project
```

### IAM Structure
```
Organization Level:
├── Organization Admin (IT Leadership)
├── Billing Admin (Finance Team)
└── Security Admin (Security Team)

Folder Level:
├── Production Folder Admin (Ops Team)
├── Development Folder Admin (Dev Team)
└── Shared Services Admin (Platform Team)

Project Level:
├── Project Editor (Development Team)
├── Project Viewer (QA Team)
└── Service Account User (Applications)
```