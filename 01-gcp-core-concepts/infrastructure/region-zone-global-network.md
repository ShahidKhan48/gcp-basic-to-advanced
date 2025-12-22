# GCP Infrastructure - Region, Zone & Global Network

## 🌍 GCP Global Infrastructure

### What is GCP Global Infrastructure?
- **Definition**: Google's worldwide network of data centers and infrastructure
- **Purpose**: Provide low-latency, high-availability cloud services globally
- **Scale**: 200+ countries, 35+ regions, 100+ zones
- **Network**: Private global fiber network

## 🗺️ Regions

### What are GCP Regions?
- **Definition**: Geographic areas containing multiple zones
- **Purpose**: Provide fault isolation and low latency
- **Current Count**: 35+ regions worldwide
- **Selection Criteria**: Latency, compliance, service availability, cost

### Popular Regions
```
Americas:
├── us-central1 (Iowa) - Primary US region
├── us-east1 (South Carolina) - East Coast
├── us-west1 (Oregon) - West Coast
└── southamerica-east1 (São Paulo) - South America

Europe:
├── europe-west1 (Belgium) - Primary EU region
├── europe-west2 (London) - UK
├── europe-west3 (Frankfurt) - Germany
└── europe-north1 (Finland) - Nordic

Asia Pacific:
├── asia-southeast1 (Singapore) - Southeast Asia
├── asia-northeast1 (Tokyo) - Japan
├── asia-south1 (Mumbai) - India
└── australia-southeast1 (Sydney) - Australia
```

### Regional Resources
- **Regional Persistent Disks**: Replicated across zones in region
- **Regional Load Balancers**: Distribute traffic within region
- **Subnets**: Regional by default in GCP
- **Cloud SQL**: Regional database instances

### Region Selection Factors
```bash
# Check available regions
gcloud compute regions list

# Get region details
gcloud compute regions describe us-central1

# Set default region
gcloud config set compute/region us-central1
```

## 🏢 Zones

### What are GCP Zones?
- **Definition**: Isolated locations within regions
- **Purpose**: Provide fault tolerance within regions
- **Naming**: Region name + letter (e.g., us-central1-a)
- **Minimum**: 3 zones per region (most have more)

### Zone Characteristics
- **Isolation**: Independent power, cooling, networking
- **Connectivity**: High-bandwidth, low-latency links between zones
- **Failure Domain**: Single zone failure doesn't affect others
- **Resource Placement**: Some resources are zone-specific

### Zone Examples
```
us-central1 Region:
├── us-central1-a
├── us-central1-b
├── us-central1-c
└── us-central1-f

europe-west1 Region:
├── europe-west1-b
├── europe-west1-c
└── europe-west1-d
```

### Zonal Resources
- **VM Instances**: Deployed in specific zones
- **Persistent Disks**: Zone-specific (unless regional)
- **GKE Node Pools**: Can span multiple zones
- **Preemptible Instances**: Zone-specific

### Zone Management
```bash
# List available zones
gcloud compute zones list

# List zones in specific region
gcloud compute zones list --filter="region:us-central1"

# Set default zone
gcloud config set compute/zone us-central1-a

# Create VM in specific zone
gcloud compute instances create my-vm \
    --zone=us-central1-b \
    --machine-type=e2-medium
```

## 🌐 Global Network

### What is Google's Global Network?
- **Definition**: Google's private worldwide network infrastructure
- **Purpose**: Connect regions and provide fast, reliable connectivity
- **Scale**: 100+ points of presence, subsea cables, edge locations
- **Benefits**: Low latency, high bandwidth, improved performance

### Network Features
- **Private Backbone**: Traffic stays on Google's network
- **Edge Locations**: 100+ edge caching locations
- **Subsea Cables**: Google-owned undersea cables
- **Peering**: Direct connections with ISPs and networks

### Global Resources
```
Global Resources:
├── Images (VM templates)
├── Snapshots (disk backups)
├── Instance Templates
├── Global Load Balancers
├── Global VPC Networks
├── Firewall Rules
├── Routes
└── SSL Certificates
```

### Network Tiers
- **Premium Tier**: Traffic routed through Google's global network
- **Standard Tier**: Traffic routed through public internet
- **Use Cases**: Premium for performance, Standard for cost optimization

```bash
# Set network tier for project
gcloud compute project-info add-metadata \
    --metadata=default-network-tier=PREMIUM

# Create instance with specific network tier
gcloud compute instances create my-vm \
    --network-tier=PREMIUM \
    --zone=us-central1-a
```

## 🔄 Multi-Region Architecture

### High Availability Patterns
```
Single Zone (Basic):
VM Instance → Single Zone
Risk: Zone failure affects service

Multi-Zone (Regional HA):
Load Balancer → Multiple Zones
Benefits: Zone failure tolerance

Multi-Region (Global HA):
Global Load Balancer → Multiple Regions
Benefits: Region failure tolerance
```

### Regional Replication
- **Cloud Storage**: Multi-regional and dual-regional buckets
- **Cloud SQL**: Cross-region replicas
- **Persistent Disks**: Regional persistent disks
- **GKE**: Multi-zonal and regional clusters

### Global Load Balancing
```bash
# Create global HTTP load balancer
gcloud compute url-maps create my-lb \
    --default-service=my-backend-service

gcloud compute target-http-proxies create my-proxy \
    --url-map=my-lb

gcloud compute forwarding-rules create my-forwarding-rule \
    --global \
    --target-http-proxy=my-proxy \
    --ports=80
```

## 📊 Latency and Performance

### Latency Considerations
- **User Location**: Choose regions close to users
- **Data Location**: Keep data close to compute
- **Network Path**: Minimize hops and distance
- **CDN**: Use Cloud CDN for static content

### Performance Optimization
```bash
# Test network latency
gcloud compute instances create test-vm \
    --zone=us-central1-a \
    --machine-type=e2-micro

# SSH and test connectivity
gcloud compute ssh test-vm --zone=us-central1-a
ping google.com
```

### Global Anycast
- **Global IP**: Single IP address served from multiple locations
- **Automatic Routing**: Traffic routed to nearest healthy backend
- **Use Cases**: Global load balancers, Cloud DNS

## 💰 Cost Considerations

### Regional Pricing Differences
- **Compute**: Prices vary by region
- **Storage**: Regional vs multi-regional pricing
- **Network**: Egress charges vary by destination
- **Currency**: Local currency pricing in some regions

### Cost Optimization
```bash
# Compare regional pricing
gcloud compute machine-types list \
    --filter="zone:us-central1-a" \
    --format="table(name,guestCpus,memoryMb,zone)"

gcloud compute machine-types list \
    --filter="zone:europe-west1-b" \
    --format="table(name,guestCpus,memoryMb,zone)"
```

### Network Egress Costs
- **Same Zone**: Free
- **Same Region**: Free
- **Different Region**: Charged
- **Internet Egress**: Charged (varies by destination)

## 🎯 Best Practices

### Region Selection
- Choose regions close to your users
- Consider data residency requirements
- Evaluate service availability in regions
- Plan for disaster recovery across regions

### Zone Distribution
- Distribute resources across multiple zones
- Use regional resources when possible
- Plan for zone failures in architecture
- Monitor zone-specific metrics

### Network Design
- Use Premium network tier for performance
- Implement global load balancing for HA
- Minimize cross-region data transfer
- Use Cloud CDN for global content delivery

### Resource Placement
- Keep compute and data in same region
- Use regional persistent disks for HA
- Consider latency requirements
- Plan for capacity and scaling

## 🔍 Monitoring and Management

### Infrastructure Monitoring
```bash
# Check resource distribution
gcloud compute instances list \
    --format="table(name,zone,status)"

# Monitor regional quotas
gcloud compute regions describe us-central1 \
    --format="table(quotas.metric,quotas.limit,quotas.usage)"

# Check zone status
gcloud compute operations list \
    --filter="zone:us-central1-a"
```

### Capacity Planning
- **Quotas**: Monitor and request quota increases
- **Availability**: Check resource availability in zones
- **Scaling**: Plan for growth across regions
- **Disaster Recovery**: Design for region failures