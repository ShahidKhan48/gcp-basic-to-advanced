# Shared Responsibility Model

## 🤝 GCP Shared Responsibility Overview

### What is the Shared Responsibility Model?
- **Definition**: Division of security responsibilities between Google and customers
- **Purpose**: Clear understanding of who is responsible for what aspects of security
- **Principle**: Google secures the infrastructure, customers secure their data and applications
- **Varies by Service**: Responsibility varies depending on the service type

## 🏗️ Google's Responsibilities (Security OF the Cloud)

### Infrastructure Security
- **Physical Security**: Data center security, access controls, environmental controls
- **Hardware Security**: Server hardware, network equipment, storage devices
- **Network Security**: Global network infrastructure, DDoS protection, network isolation
- **Hypervisor Security**: Virtualization layer security and isolation

### Platform Security
- **Host Operating System**: Patching and maintenance of host OS
- **Virtualization Infrastructure**: Hypervisor updates and security
- **Network Controls**: Network infrastructure security
- **Physical Access**: Data center physical access controls

### Service-Level Security
- **Managed Services**: Security of fully managed services (Cloud SQL, BigQuery, etc.)
- **API Security**: Security of GCP APIs and control plane
- **Identity Infrastructure**: Google's identity and authentication systems
- **Compliance**: Infrastructure compliance certifications

### Google's Security Measures
```
Physical Security:
├── Biometric access controls
├── Security cameras and monitoring
├── 24/7 security personnel
└── Environmental controls

Network Security:
├── Private global network
├── DDoS protection
├── Network segmentation
└── Encryption in transit

Infrastructure Security:
├── Hardware security modules
├── Secure boot processes
├── Regular security audits
└── Vulnerability management
```

## 👤 Customer Responsibilities (Security IN the Cloud)

### Data Security
- **Data Classification**: Classify and label sensitive data
- **Data Encryption**: Encrypt sensitive data at rest and in transit
- **Data Access Controls**: Control who can access data
- **Data Backup and Recovery**: Implement backup and disaster recovery

### Application Security
- **Application Code**: Secure coding practices and vulnerability management
- **Application Configuration**: Secure configuration of applications
- **Runtime Security**: Monitor and secure running applications
- **Dependency Management**: Manage and secure third-party dependencies

### Identity and Access Management
- **User Management**: Manage user accounts and access
- **Authentication**: Implement strong authentication mechanisms
- **Authorization**: Define and enforce access policies
- **Service Accounts**: Manage service account keys and permissions

### Operating System and Network
- **Guest OS**: Patching and maintenance of guest operating systems
- **Network Configuration**: Configure firewalls, VPCs, and network security
- **Endpoint Security**: Secure endpoints and client devices
- **Network Monitoring**: Monitor network traffic and detect anomalies

### Customer Security Responsibilities
```
Identity & Access:
├── IAM policy management
├── Service account key rotation
├── Multi-factor authentication
└── Regular access reviews

Data Protection:
├── Data encryption (customer-managed keys)
├── Data classification and labeling
├── Backup and recovery procedures
└── Data retention policies

Application Security:
├── Secure code development
├── Vulnerability scanning
├── Security testing
└── Incident response
```

## 🔄 Service-Specific Responsibilities

### Infrastructure as a Service (IaaS) - Compute Engine
```
Google Responsibilities:
├── Physical infrastructure
├── Hypervisor security
├── Network infrastructure
└── Hardware maintenance

Customer Responsibilities:
├── Guest operating system
├── Application software
├── Data encryption
├── Network configuration
├── Firewall rules
└── Access management
```

### Platform as a Service (PaaS) - App Engine
```
Google Responsibilities:
├── Infrastructure security
├── Platform runtime security
├── Operating system maintenance
├── Network security
└── Scaling and availability

Customer Responsibilities:
├── Application code security
├── Data protection
├── Access controls
├── Application configuration
└── User authentication
```

### Software as a Service (SaaS) - G Suite/Workspace
```
Google Responsibilities:
├── Application security
├── Infrastructure security
├── Data center security
├── Network security
├── Platform maintenance
└── Availability and scaling

Customer Responsibilities:
├── User access management
├── Data governance
├── Device management
├── Email security policies
└── Data sharing controls
```

### Container Services - GKE
```
Google Responsibilities:
├── Kubernetes control plane
├── Node infrastructure
├── Network security
└── Cluster upgrades (in managed mode)

Customer Responsibilities:
├── Container images security
├── Application security
├── Kubernetes RBAC
├── Network policies
├── Workload identity
└── Secret management
```

## 🛡️ Security Best Practices by Layer

### Infrastructure Layer
```bash
# Enable OS Login for better access control
gcloud compute project-info add-metadata \
    --metadata enable-oslogin=TRUE

# Use private Google access for VMs without external IPs
gcloud compute networks subnets update SUBNET_NAME \
    --region=REGION \
    --enable-private-ip-google-access
```

### Platform Layer
```bash
# Enable audit logging
gcloud logging sinks create my-audit-sink \
    bigquery.googleapis.com/projects/PROJECT_ID/datasets/audit_logs \
    --log-filter='protoPayload.serviceName="compute.googleapis.com"'

# Set up VPC firewall rules
gcloud compute firewall-rules create allow-internal \
    --allow tcp,udp,icmp \
    --source-ranges 10.0.0.0/8
```

### Application Layer
```python
# Example: Secure application configuration
import os
from google.cloud import secretmanager

def get_secret(secret_id):
    """Retrieve secret from Secret Manager"""
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{PROJECT_ID}/secrets/{secret_id}/versions/latest"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")

# Use secrets instead of hardcoded values
database_password = get_secret("database-password")
```

### Data Layer
```bash
# Enable encryption with customer-managed keys
gcloud compute disks create my-disk \
    --size=100GB \
    --kms-key=projects/PROJECT_ID/locations/LOCATION/keyRings/RING_NAME/cryptoKeys/KEY_NAME

# Set up Cloud KMS for encryption
gcloud kms keyrings create my-keyring \
    --location=global

gcloud kms keys create my-key \
    --location=global \
    --keyring=my-keyring \
    --purpose=encryption
```

## 📊 Compliance and Certifications

### Google's Compliance
- **SOC 1/2/3**: Service Organization Control reports
- **ISO 27001**: Information security management
- **PCI DSS**: Payment card industry standards
- **HIPAA**: Healthcare information protection
- **FedRAMP**: US government cloud security

### Customer Compliance Responsibilities
- **Data Residency**: Ensure data is stored in compliant regions
- **Access Controls**: Implement required access controls
- **Audit Trails**: Maintain audit logs and trails
- **Risk Assessments**: Conduct regular security assessments
- **Incident Response**: Develop and test incident response procedures

## 🔍 Monitoring and Auditing

### Google's Monitoring
- **Security Operations Center**: 24/7 monitoring
- **Threat Detection**: Advanced threat detection systems
- **Vulnerability Management**: Regular security assessments
- **Incident Response**: Dedicated security incident response team

### Customer Monitoring Tools
```bash
# Set up Cloud Security Command Center
gcloud scc sources list --organization=ORGANIZATION_ID

# Enable VPC Flow Logs
gcloud compute networks subnets update SUBNET_NAME \
    --region=REGION \
    --enable-flow-logs

# Set up alerting policies
gcloud alpha monitoring policies create --policy-from-file=policy.yaml
```

### Audit Logging
```yaml
# Cloud Audit Logs configuration
auditConfigs:
- service: compute.googleapis.com
  auditLogConfigs:
  - logType: ADMIN_READ
  - logType: DATA_READ
  - logType: DATA_WRITE
- service: storage.googleapis.com
  auditLogConfigs:
  - logType: ADMIN_READ
  - logType: DATA_READ
  - logType: DATA_WRITE
```

## 🎯 Best Practices Summary

### For Google (Infrastructure)
- Maintain physical security of data centers
- Secure the global network infrastructure
- Provide secure APIs and control plane
- Maintain compliance certifications
- Offer security tools and services

### For Customers (Data and Applications)
- Implement strong identity and access management
- Encrypt sensitive data with customer-managed keys
- Secure application code and configurations
- Monitor and audit access and activities
- Maintain incident response procedures
- Regular security assessments and updates

### Shared Responsibilities
- **Communication**: Clear communication about security incidents
- **Documentation**: Maintain security documentation and procedures
- **Training**: Security awareness and training programs
- **Continuous Improvement**: Regular review and improvement of security practices