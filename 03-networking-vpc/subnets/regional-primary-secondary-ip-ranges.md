# VPC Subnets - Regional, Primary IP Range & Secondary IP Range

## 🌐 GCP Subnet Overview

### What are Subnets?
- **Definition**: Regional IP address ranges within a VPC network
- **Scope**: Regional resource (spans all zones in a region)
- **Purpose**: Organize and isolate resources within VPC
- **IP Ranges**: Primary and secondary IP ranges

## 🗺️ Regional Subnets

### Regional Nature
- **Regional Resource**: Subnets span all zones within a region
- **Zone Flexibility**: VMs can be placed in any zone within the subnet's region
- **High Availability**: Natural multi-zone deployment capability
- **Simplified Management**: Single subnet per region instead of per zone

### Creating Regional Subnets
```bash
# Create subnet in us-central1 region
gcloud compute networks subnets create web-subnet \
    --network=my-vpc \
    --range=10.1.1.0/24 \
    --region=us-central1

# Create subnet in europe-west1 region
gcloud compute networks subnets create web-subnet-eu \
    --network=my-vpc \
    --range=10.1.2.0/24 \
    --region=europe-west1

# List subnets
gcloud compute networks subnets list

# Describe subnet
gcloud compute networks subnets describe web-subnet \
    --region=us-central1
```

## 🔢 Primary IP Range

### What is Primary IP Range?
- **Definition**: Main IP address range for the subnet
- **Purpose**: Assign IP addresses to VM instances
- **Format**: CIDR notation (e.g., 10.1.1.0/24)
- **Size**: Cannot be changed after creation

### Primary IP Range Planning
```bash
# Common IP range patterns
10.0.0.0/8     # Large organization (16.7M addresses)
172.16.0.0/12  # Medium organization (1M addresses)
192.168.0.0/16 # Small organization (65K addresses)

# Subnet sizing examples
/24 = 256 addresses (254 usable)
/25 = 128 addresses (126 usable)
/26 = 64 addresses (62 usable)
/27 = 32 addresses (30 usable)
```

### Primary Range Configuration
```bash
# Create subnet with specific primary range
gcloud compute networks subnets create app-subnet \
    --network=my-vpc \
    --range=10.2.1.0/24 \
    --region=us-central1

# Reserved IP addresses in each subnet:
# Network address: 10.2.1.0
# Gateway address: 10.2.1.1
# Broadcast address: 10.2.1.255
# Google reserved: 10.2.1.2, 10.2.1.3
```

## 🔄 Secondary IP Range (GKE)

### What are Secondary IP Ranges?
- **Definition**: Additional IP ranges for specialized use cases
- **Primary Use**: Google Kubernetes Engine (GKE) pods and services
- **Alias IPs**: Support for alias IP addresses
- **Flexibility**: Can be added after subnet creation

### GKE Secondary Ranges
```bash
# Create subnet with secondary ranges for GKE
gcloud compute networks subnets create gke-subnet \
    --network=my-vpc \
    --range=10.3.1.0/24 \
    --secondary-range=pods=10.3.64.0/18,services=10.3.128.0/20 \
    --region=us-central1

# Secondary range breakdown:
# Primary: 10.3.1.0/24 (nodes)
# Pods: 10.3.64.0/18 (16,384 pod IPs)
# Services: 10.3.128.0/20 (4,096 service IPs)
```

### Adding Secondary Ranges
```bash
# Add secondary range to existing subnet
gcloud compute networks subnets update existing-subnet \
    --add-secondary-ranges=new-range=10.4.0.0/16 \
    --region=us-central1

# Remove secondary range
gcloud compute networks subnets update existing-subnet \
    --remove-secondary-ranges=old-range \
    --region=us-central1
```

## 🔧 Subnet Configuration

### Subnet Features
```bash
# Create subnet with all features
gcloud compute networks subnets create full-featured-subnet \
    --network=my-vpc \
    --range=10.5.1.0/24 \
    --region=us-central1 \
    --enable-private-ip-google-access \
    --enable-flow-logs \
    --logging-aggregation-interval=INTERVAL_5_SEC \
    --logging-flow-sampling=0.5 \
    --logging-metadata=INCLUDE_ALL_METADATA
```

### Private Google Access
```bash
# Enable Private Google Access
gcloud compute networks subnets update my-subnet \
    --region=us-central1 \
    --enable-private-ip-google-access

# Benefits:
# - VMs without external IPs can access Google APIs
# - Access to Cloud Storage, BigQuery, etc.
# - No internet gateway required
```

### VPC Flow Logs
```bash
# Enable VPC Flow Logs
gcloud compute networks subnets update my-subnet \
    --region=us-central1 \
    --enable-flow-logs \
    --logging-aggregation-interval=INTERVAL_10_MIN \
    --logging-flow-sampling=0.1

# Flow log configuration options:
# Aggregation intervals: 5_SEC, 30_SEC, 1_MIN, 5_MIN, 10_MIN, 15_MIN
# Sampling rates: 0.0 to 1.0
# Metadata: EXCLUDE_ALL, INCLUDE_ALL, CUSTOM
```

## 🏗️ Subnet Architecture Patterns

### Three-Tier Architecture
```bash
# Web tier subnet
gcloud compute networks subnets create web-tier \
    --network=prod-vpc \
    --range=10.1.1.0/24 \
    --region=us-central1

# Application tier subnet
gcloud compute networks subnets create app-tier \
    --network=prod-vpc \
    --range=10.1.2.0/24 \
    --region=us-central1 \
    --enable-private-ip-google-access

# Database tier subnet
gcloud compute networks subnets create db-tier \
    --network=prod-vpc \
    --range=10.1.3.0/24 \
    --region=us-central1 \
    --enable-private-ip-google-access
```

### Multi-Region Deployment
```bash
# US Central region subnets
gcloud compute networks subnets create us-web \
    --network=global-vpc \
    --range=10.1.0.0/20 \
    --region=us-central1

gcloud compute networks subnets create us-app \
    --network=global-vpc \
    --range=10.1.16.0/20 \
    --region=us-central1

# Europe West region subnets
gcloud compute networks subnets create eu-web \
    --network=global-vpc \
    --range=10.2.0.0/20 \
    --region=europe-west1

gcloud compute networks subnets create eu-app \
    --network=global-vpc \
    --range=10.2.16.0/20 \
    --region=europe-west1
```

### GKE Optimized Subnets
```bash
# GKE cluster subnet with optimized secondary ranges
gcloud compute networks subnets create gke-cluster-subnet \
    --network=gke-vpc \
    --range=10.0.0.0/22 \
    --secondary-range=gke-pods=10.4.0.0/14,gke-services=10.8.0.0/20 \
    --region=us-central1 \
    --enable-private-ip-google-access

# IP allocation:
# Nodes: 10.0.0.0/22 (1,024 IPs for nodes)
# Pods: 10.4.0.0/14 (262,144 IPs for pods)
# Services: 10.8.0.0/20 (4,096 IPs for services)
```

## 📊 Subnet Monitoring

### Subnet Utilization
```bash
# Check subnet IP utilization
gcloud compute networks subnets describe my-subnet \
    --region=us-central1 \
    --format="table(name,ipCidrRange,gatewayAddress)"

# List instances in subnet
gcloud compute instances list \
    --filter="networkInterfaces.subnetwork:my-subnet" \
    --format="table(name,zone,networkInterfaces[0].networkIP)"
```

### Flow Logs Analysis
```bash
# Query VPC Flow Logs in BigQuery
SELECT
  src_ip,
  dest_ip,
  src_port,
  dest_port,
  protocol,
  SUM(bytes_sent) as total_bytes
FROM `project.dataset.vpc_flows`
WHERE DATE(start_time) = CURRENT_DATE()
GROUP BY src_ip, dest_ip, src_port, dest_port, protocol
ORDER BY total_bytes DESC
LIMIT 100
```

## 💰 Subnet Pricing

### Subnet Costs
- **Subnets**: Free to create and maintain
- **IP Addresses**: External IPs are charged
- **Data Transfer**: Cross-zone and cross-region charges apply
- **VPC Flow Logs**: Storage and analysis costs
- **Private Google Access**: Free

### Cost Optimization
```bash
# Use internal IPs when possible
gcloud compute instances create my-vm \
    --subnet=my-subnet \
    --no-address \
    --zone=us-central1-a

# Optimize flow log sampling
gcloud compute networks subnets update my-subnet \
    --region=us-central1 \
    --logging-flow-sampling=0.1  # 10% sampling
```

## 🎯 Best Practices

### IP Planning
- Plan IP ranges carefully to avoid conflicts
- Use RFC 1918 private IP ranges
- Leave room for growth in each subnet
- Document IP allocation strategy

### Regional Distribution
- Create subnets in multiple regions for HA
- Keep related resources in same region
- Use consistent naming conventions
- Plan for disaster recovery

### GKE Integration
- Size secondary ranges appropriately for pod count
- Use /14 or larger for pod ranges in large clusters
- Plan service IP ranges for cluster services
- Enable Private Google Access for node subnets

### Security and Monitoring
- Enable VPC Flow Logs for security monitoring
- Use Private Google Access to reduce external IPs
- Implement proper firewall rules per subnet
- Regular monitoring of IP utilization