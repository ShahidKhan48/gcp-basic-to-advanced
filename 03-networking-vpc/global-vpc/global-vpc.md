# Global VPC

## 🌐 Google Cloud VPC Overview

### What is a VPC?
- **Definition**: Virtual Private Cloud - isolated network environment in Google Cloud
- **Scope**: Global resource spanning all regions
- **Purpose**: Provide secure, isolated networking for your resources
- **Default**: Every project has a default VPC network

## 🌍 Global Nature of GCP VPC

### Global VPC Characteristics
- **Global Resource**: Single VPC spans all regions and zones
- **No Regional Boundaries**: Unlike AWS, GCP VPCs are not region-specific
- **Unified Management**: Single network configuration across all locations
- **Global Routing**: Traffic can flow between regions within the VPC

### Benefits of Global VPC
```
Traditional Regional Networks:
Region A VPC ←→ VPN/Peering ←→ Region B VPC

GCP Global VPC:
Single VPC spanning Region A, Region B, Region C...
```

### Global VPC Features
- **Cross-Region Communication**: Resources in different regions communicate privately
- **Simplified Architecture**: No need for complex inter-region connectivity
- **Consistent IP Space**: Single IP address space across all regions
- **Global Load Balancing**: Native support for global load balancers

## 🔧 VPC Management

### Creating VPC Networks
```bash
# Create custom VPC network
gcloud compute networks create my-vpc \
    --subnet-mode=custom \
    --bgp-routing-mode=global

# Create auto-mode VPC (not recommended for production)
gcloud compute networks create auto-vpc \
    --subnet-mode=auto

# List VPC networks
gcloud compute networks list

# Describe VPC network
gcloud compute networks describe my-vpc
```

### VPC Modes
```bash
# Auto Mode VPC
- Automatically creates subnets in each region
- Uses predefined IP ranges (10.128.0.0/9)
- Simple but less flexible
- Can be converted to custom mode (one-way)

# Custom Mode VPC
- Manual subnet creation
- Full control over IP ranges
- Recommended for production
- More flexible and secure
```

### Default VPC
```bash
# View default VPC
gcloud compute networks describe default

# Default VPC characteristics:
- Auto-mode network
- Subnets in every region
- Default firewall rules
- Internet gateway configured
```

## 🌐 Global Routing

### BGP Routing Modes
```bash
# Regional BGP Routing
gcloud compute networks create my-vpc \
    --subnet-mode=custom \
    --bgp-routing-mode=regional

# Global BGP Routing (recommended)
gcloud compute networks create my-vpc \
    --subnet-mode=custom \
    --bgp-routing-mode=global
```

### Routing Mode Comparison
```
Regional Routing:
- Routes learned in one region stay in that region
- Cross-region traffic goes through internet
- Lower cost but higher latency

Global Routing:
- Routes shared across all regions
- Cross-region traffic stays on Google network
- Higher cost but lower latency and better security
```

### Route Management
```bash
# List routes
gcloud compute routes list

# Create custom route
gcloud compute routes create my-route \
    --network=my-vpc \
    --destination-range=192.168.1.0/24 \
    --next-hop-gateway=default-internet-gateway \
    --priority=1000

# Delete route
gcloud compute routes delete my-route
```

## 🔗 VPC Connectivity

### Internal Connectivity
- **Same VPC**: All resources can communicate using internal IPs
- **Cross-Region**: Traffic stays on Google's private network
- **No NAT Required**: Direct communication using private IPs
- **Firewall Control**: Traffic controlled by firewall rules

### External Connectivity
```bash
# Internet Gateway (automatic)
- Provides internet access for resources with external IPs
- Automatically configured for all VPCs
- No additional configuration required

# Cloud NAT (for private instances)
gcloud compute routers create my-router \
    --network=my-vpc \
    --region=us-central1

gcloud compute routers nats create my-nat \
    --router=my-router \
    --region=us-central1 \
    --nat-all-subnet-ip-ranges \
    --auto-allocate-nat-external-ips
```

## 🏗️ VPC Architecture Patterns

### Single VPC Architecture
```
Single Global VPC
├── Subnet A (us-central1)
├── Subnet B (europe-west1)
├── Subnet C (asia-southeast1)
└── Global firewall rules
```

### Multi-VPC Architecture
```
Production VPC
├── Web Tier Subnets
├── App Tier Subnets
└── DB Tier Subnets

Development VPC
├── Dev Subnets
└── Test Subnets

Shared Services VPC
├── Monitoring Subnets
└── Logging Subnets
```

### Hub and Spoke Architecture
```
Hub VPC (Shared Services)
├── VPN Gateway
├── Firewall Appliances
└── Shared Resources

Spoke VPCs
├── Production VPC → Peered to Hub
├── Development VPC → Peered to Hub
└── Partner VPC → Peered to Hub
```

## 🔧 VPC Configuration Examples

### Production VPC Setup
```bash
# Create production VPC
gcloud compute networks create prod-vpc \
    --subnet-mode=custom \
    --bgp-routing-mode=global

# Create subnets in multiple regions
gcloud compute networks subnets create prod-web-us \
    --network=prod-vpc \
    --range=10.1.1.0/24 \
    --region=us-central1

gcloud compute networks subnets create prod-web-eu \
    --network=prod-vpc \
    --range=10.1.2.0/24 \
    --region=europe-west1

gcloud compute networks subnets create prod-app-us \
    --network=prod-vpc \
    --range=10.1.11.0/24 \
    --region=us-central1

gcloud compute networks subnets create prod-db-us \
    --network=prod-vpc \
    --range=10.1.21.0/24 \
    --region=us-central1
```

### Development VPC Setup
```bash
# Create development VPC
gcloud compute networks create dev-vpc \
    --subnet-mode=custom \
    --bgp-routing-mode=regional

# Create development subnets
gcloud compute networks subnets create dev-subnet \
    --network=dev-vpc \
    --range=10.2.1.0/24 \
    --region=us-central1
```

## 📊 VPC Monitoring and Logging

### VPC Flow Logs
```bash
# Enable VPC Flow Logs on subnet
gcloud compute networks subnets update SUBNET_NAME \
    --region=REGION \
    --enable-flow-logs \
    --logging-aggregation-interval=INTERVAL_5_SEC \
    --logging-flow-sampling=0.5 \
    --logging-metadata=INCLUDE_ALL_METADATA
```

### Firewall Logs
```bash
# Create firewall rule with logging
gcloud compute firewall-rules create allow-ssh-with-logging \
    --network=my-vpc \
    --allow=tcp:22 \
    --source-ranges=0.0.0.0/0 \
    --enable-logging
```

### Network Monitoring
```bash
# View network topology
gcloud compute networks describe my-vpc \
    --format="table(name,IPv4Range,gatewayIPv4)"

# Monitor network usage
gcloud logging read "resource.type=gce_subnetwork" \
    --limit=10 \
    --format="table(timestamp,resource.labels.subnetwork_name,jsonPayload.bytes_sent)"
```

## 💰 VPC Pricing

### VPC Costs
- **VPC Networks**: Free
- **Subnets**: Free
- **Internal Traffic**: Free within same zone
- **Cross-Zone Traffic**: Charged within same region
- **Cross-Region Traffic**: Higher charges
- **External IP**: Charged per hour
- **NAT Gateway**: Charged for processing and bandwidth

### Cost Optimization
```bash
# Use internal IPs when possible
gcloud compute instances create my-vm \
    --no-address \
    --subnet=my-subnet \
    --zone=us-central1-a

# Optimize cross-region traffic
# Keep related resources in same region
# Use regional persistent disks
# Implement caching strategies
```

## 🎯 Best Practices

### VPC Design
- Use custom mode VPCs for production
- Plan IP address ranges carefully
- Implement network segmentation
- Use descriptive naming conventions

### Security
- Follow principle of least privilege
- Use private Google access when possible
- Implement proper firewall rules
- Enable VPC Flow Logs for monitoring

### Performance
- Keep related resources in same region/zone
- Use global routing for multi-region applications
- Implement proper load balancing
- Monitor network performance metrics

### Management
- Use Infrastructure as Code (Terraform)
- Implement proper tagging and labeling
- Document network architecture
- Regular security and performance reviews