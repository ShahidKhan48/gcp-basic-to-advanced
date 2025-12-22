# VM Access - OS Login & SSH via IAM

## 🔐 VM Access Overview

### Access Methods
- **OS Login**: IAM-based SSH access (recommended)
- **Metadata SSH Keys**: Traditional SSH key management
- **Serial Console**: Emergency access method
- **IAM Integration**: Role-based access control

## 🔑 OS Login

### What is OS Login?
- **Definition**: IAM-based SSH access to VM instances
- **Purpose**: Centralized user management and access control
- **Benefits**: No need to manage SSH keys manually, audit trails, temporary access
- **Integration**: Works with existing IAM policies and roles

### OS Login Features
- **Automatic User Creation**: Creates Linux users based on IAM identities
- **SSH Key Management**: Automatically manages SSH keys
- **Sudo Access**: Configurable sudo permissions
- **Audit Logging**: All access logged to Cloud Audit Logs
- **Two-Factor Authentication**: Supports 2FA for enhanced security

### Enabling OS Login
```bash
# Enable OS Login at project level
gcloud compute project-info add-metadata \
    --metadata enable-oslogin=TRUE

# Enable OS Login for specific instance
gcloud compute instances add-metadata INSTANCE_NAME \
    --metadata enable-oslogin=TRUE \
    --zone=ZONE

# Enable OS Login with 2FA
gcloud compute project-info add-metadata \
    --metadata enable-oslogin=TRUE,enable-oslogin-2fa=TRUE
```

### OS Login IAM Roles
```bash
# Grant OS Login role
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="user:alice@company.com" \
    --role="roles/compute.osLogin"

# Grant OS Admin Login role (sudo access)
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="user:admin@company.com" \
    --role="roles/compute.osAdminLogin"

# Grant instance-specific access
gcloud compute instances add-iam-policy-binding INSTANCE_NAME \
    --zone=ZONE \
    --member="user:developer@company.com" \
    --role="roles/compute.osLogin"
```

### OS Login User Management
```bash
# View OS Login profile
gcloud compute os-login describe-profile

# Add SSH key to OS Login profile
gcloud compute os-login ssh-keys add \
    --key-file=~/.ssh/id_rsa.pub

# List SSH keys in OS Login profile
gcloud compute os-login ssh-keys list

# Remove SSH key from OS Login profile
gcloud compute os-login ssh-keys remove \
    --key=KEY_FINGERPRINT
```

## 🔐 SSH via IAM

### IAM-Based SSH Access
- **Integration**: SSH access controlled by IAM policies
- **Granular Control**: Instance-level and project-level permissions
- **Temporary Access**: Grant temporary access through IAM
- **Service Accounts**: SSH access for service accounts

### SSH Access Roles
```bash
# Compute Instance Admin (full VM control)
roles/compute.instanceAdmin

# Compute OS Login (SSH access)
roles/compute.osLogin

# Compute OS Admin Login (SSH with sudo)
roles/compute.osAdminLogin

# Compute Viewer (read-only access)
roles/compute.viewer
```

### Connecting with OS Login
```bash
# Connect using gcloud (automatic OS Login)
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE

# Connect with specific user
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE \
    --ssh-flag="-o UserKnownHostsFile=/dev/null"

# Connect using external SSH client
ssh -i ~/.ssh/google_compute_engine \
    USERNAME@EXTERNAL_IP

# Get OS Login username
gcloud compute os-login describe-profile \
    --format="value(posixAccounts[0].username)"
```

### SSH Key Management
```bash
# Generate SSH key pair
ssh-keygen -t rsa -f ~/.ssh/google_compute_engine -C USERNAME

# Add public key to OS Login
gcloud compute os-login ssh-keys add \
    --key-file=~/.ssh/google_compute_engine.pub

# Connect using the key
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE \
    --ssh-key-file=~/.ssh/google_compute_engine
```

## 🔧 Advanced Access Configuration

### Conditional IAM Policies
```yaml
# Example: Time-based access
bindings:
- members:
  - user:developer@company.com
  role: roles/compute.osLogin
  condition:
    title: "Business hours access"
    description: "Allow access only during business hours"
    expression: |
      request.time.getHours() >= 9 && 
      request.time.getHours() <= 17 &&
      request.time.getDayOfWeek() >= 1 && 
      request.time.getDayOfWeek() <= 5
```

### Service Account SSH Access
```bash
# Create service account
gcloud iam service-accounts create vm-access-sa \
    --display-name="VM Access Service Account"

# Grant OS Login role to service account
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:vm-access-sa@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/compute.osLogin"

# Impersonate service account for SSH
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE \
    --impersonate-service-account=vm-access-sa@PROJECT_ID.iam.gserviceaccount.com
```

### Custom SSH Configuration
```bash
# ~/.ssh/config
Host gcp-vm
    HostName EXTERNAL_IP
    User USERNAME
    IdentityFile ~/.ssh/google_compute_engine
    UserKnownHostsFile /dev/null
    CheckHostIP no
    StrictHostKeyChecking no

# Connect using SSH config
ssh gcp-vm
```

## 🛡️ Security Best Practices

### OS Login Security
```bash
# Enable 2FA for enhanced security
gcloud compute project-info add-metadata \
    --metadata enable-oslogin-2fa=TRUE

# Restrict SSH to specific IP ranges
gcloud compute firewall-rules create allow-ssh-from-office \
    --allow tcp:22 \
    --source-ranges=203.0.113.0/24 \
    --target-tags=ssh-allowed

# Apply tag to instances
gcloud compute instances add-tags INSTANCE_NAME \
    --tags=ssh-allowed \
    --zone=ZONE
```

### Access Monitoring
```bash
# View SSH access logs
gcloud logging read "resource.type=gce_instance AND protoPayload.methodName=compute.instances.osLogin" \
    --limit=50 \
    --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.resourceName)"

# Set up log-based alerts
gcloud alpha logging sinks create ssh-access-sink \
    pubsub.googleapis.com/projects/PROJECT_ID/topics/ssh-alerts \
    --log-filter='resource.type=gce_instance AND protoPayload.methodName=compute.instances.osLogin'
```

### Network Security
```bash
# Create restrictive firewall rule
gcloud compute firewall-rules create allow-ssh-iap \
    --direction=INGRESS \
    --priority=1000 \
    --network=default \
    --action=ALLOW \
    --rules=tcp:22 \
    --source-ranges=35.235.240.0/20 \
    --target-tags=iap-ssh

# Use Identity-Aware Proxy for SSH
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE \
    --tunnel-through-iap
```

## 🔍 Troubleshooting Access Issues

### Common Issues and Solutions
```bash
# Check OS Login status
gcloud compute project-info describe \
    --format="value(commonInstanceMetadata.items[key=enable-oslogin].value)"

# Verify IAM permissions
gcloud projects get-iam-policy PROJECT_ID \
    --flatten="bindings[].members" \
    --format="table(bindings.role,bindings.members)" \
    --filter="bindings.members:user@company.com"

# Check instance metadata
gcloud compute instances describe INSTANCE_NAME \
    --zone=ZONE \
    --format="value(metadata.items[key=enable-oslogin].value)"

# Test connectivity
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE \
    --dry-run
```

### Debug SSH Connection
```bash
# Enable verbose SSH output
gcloud compute ssh INSTANCE_NAME \
    --zone=ZONE \
    --ssh-flag="-vvv"

# Check serial console output
gcloud compute instances get-serial-port-output INSTANCE_NAME \
    --zone=ZONE

# Connect via serial console (emergency access)
gcloud compute connect-to-serial-port INSTANCE_NAME \
    --zone=ZONE
```

## 📊 Access Management Automation

### Automated User Provisioning
```python
# Python script for automated access management
from googleapiclient import discovery
from google.oauth2 import service_account

def grant_vm_access(user_email, instance_name, zone, project_id):
    """Grant OS Login access to a user for specific VM"""
    
    credentials = service_account.Credentials.from_service_account_file(
        'service-account-key.json'
    )
    
    service = discovery.build('compute', 'v1', credentials=credentials)
    
    # Get current IAM policy
    request = service.instances().getIamPolicy(
        project=project_id,
        zone=zone,
        resource=instance_name
    )
    policy = request.execute()
    
    # Add new binding
    new_binding = {
        'role': 'roles/compute.osLogin',
        'members': [f'user:{user_email}']
    }
    
    if 'bindings' not in policy:
        policy['bindings'] = []
    
    policy['bindings'].append(new_binding)
    
    # Set updated policy
    set_request = service.instances().setIamPolicy(
        project=project_id,
        zone=zone,
        resource=instance_name,
        body=policy
    )
    
    return set_request.execute()
```

### Terraform Configuration
```hcl
# Terraform configuration for OS Login
resource "google_compute_project_metadata" "oslogin" {
  metadata = {
    enable-oslogin = "TRUE"
    enable-oslogin-2fa = "TRUE"
  }
}

resource "google_project_iam_binding" "oslogin_users" {
  project = var.project_id
  role    = "roles/compute.osLogin"

  members = [
    "user:alice@company.com",
    "user:bob@company.com",
  ]
}

resource "google_project_iam_binding" "oslogin_admins" {
  project = var.project_id
  role    = "roles/compute.osAdminLogin"

  members = [
    "user:admin@company.com",
  ]
}
```

## 🎯 Best Practices Summary

### Security
- Always use OS Login instead of metadata SSH keys
- Enable 2FA for sensitive environments
- Use IAM conditions for time-based or IP-based access
- Regular audit of SSH access logs

### Access Management
- Grant minimal required permissions
- Use groups for managing multiple users
- Implement temporary access for contractors
- Document access procedures and policies

### Monitoring
- Enable audit logging for all SSH access
- Set up alerts for unusual access patterns
- Regular review of access permissions
- Monitor failed login attempts

### Automation
- Use Infrastructure as Code for access policies
- Automate user provisioning and deprovisioning
- Implement self-service access requests
- Regular cleanup of unused access permissions