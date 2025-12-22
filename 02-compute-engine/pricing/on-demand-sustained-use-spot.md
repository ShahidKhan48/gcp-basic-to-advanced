# Compute Engine Pricing - On-Demand, Sustained Use & Spot

## 💰 Compute Engine Pricing Overview

### Pricing Components
- **Machine Type**: CPU and memory costs
- **Storage**: Boot disk and persistent disk costs
- **Network**: Egress traffic charges
- **Images**: Premium image charges (Windows, RHEL, etc.)
- **GPUs**: Graphics processing unit costs

## ⚡ On-Demand Pricing

### What is On-Demand Pricing?
- **Definition**: Pay-per-second billing for VM instances
- **Minimum**: 1-minute minimum charge
- **Flexibility**: Start and stop instances anytime
- **Use Cases**: Variable workloads, development, testing

### On-Demand Characteristics
- **No Commitment**: No long-term contracts required
- **Highest Cost**: Most expensive pricing option
- **Immediate Availability**: Resources available instantly
- **Full Control**: Complete control over instance lifecycle

### On-Demand Pricing Examples
```bash
# US Central1 pricing (approximate)
e2-micro:     $0.008/hour  ($5.84/month)
e2-small:     $0.017/hour  ($12.41/month)
e2-medium:    $0.034/hour  ($24.82/month)
e2-standard-2: $0.067/hour ($48.91/month)
n2-standard-4: $0.194/hour ($141.62/month)
c2-standard-4: $0.212/hour ($154.76/month)
```

### Cost Calculation
```bash
# Calculate monthly cost
# Formula: Hourly rate × 24 hours × 30 days

# Example: e2-standard-2
Hourly rate: $0.067
Daily cost: $0.067 × 24 = $1.608
Monthly cost: $1.608 × 30 = $48.24

# Check current pricing
gcloud compute machine-types describe e2-standard-2 \
    --zone=us-central1-a \
    --format="value(name,guestCpus,memoryMb)"
```

## 📈 Sustained Use Discounts

### What are Sustained Use Discounts?
- **Definition**: Automatic discounts for running VMs for significant portions of the month
- **Threshold**: Discounts start after 25% of the month
- **Maximum**: Up to 30% discount for running entire month
- **Automatic**: Applied automatically, no action required

### Sustained Use Discount Tiers
```
Usage Duration    Discount
25% of month      0%
50% of month      10%
75% of month      20%
100% of month     30%
```

### How Sustained Use Works
```bash
# Example: VM running for entire month
Base cost: $100/month
Sustained use discount: 30%
Final cost: $100 - $30 = $70/month

# Partial month example (15 days)
Base cost: $50 (15 days)
Usage: 50% of month
Discount: 10%
Final cost: $50 - $5 = $45
```

### Sustained Use Benefits
- **Automatic**: No need to commit upfront
- **Flexible**: Works with any usage pattern
- **Stackable**: Combines with other discounts
- **Per-Project**: Calculated per project basis

### Monitoring Sustained Use
```bash
# View sustained use discounts in billing
gcloud billing accounts list

# Check usage patterns
gcloud compute instances list \
    --format="table(name,status,creationTimestamp)"

# Analyze costs with sustained use
gcloud billing budgets list --billing-account=BILLING_ACCOUNT_ID
```

## 🎯 Spot Instances (Preemptible)

### What are Spot Instances?
- **Definition**: Excess compute capacity offered at significantly reduced prices
- **Discount**: Up to 80% cheaper than on-demand pricing
- **Interruption**: Can be terminated with 30-second notice
- **Availability**: Subject to capacity availability

### Spot Instance Characteristics
- **Short-lived**: Maximum 24-hour runtime
- **Interruptible**: Google can reclaim at any time
- **No SLA**: No availability guarantee
- **Batch Workloads**: Ideal for fault-tolerant applications

### Spot Pricing Examples
```bash
# Spot vs On-Demand pricing comparison
Machine Type    On-Demand    Spot        Savings
e2-standard-2   $0.067/hr    $0.020/hr   70%
n2-standard-4   $0.194/hr    $0.058/hr   70%
c2-standard-4   $0.212/hr    $0.064/hr   70%
```

### Creating Spot Instances
```bash
# Create spot instance
gcloud compute instances create my-spot-vm \
    --preemptible \
    --machine-type=e2-standard-2 \
    --zone=us-central1-a

# Create spot instance with startup script
gcloud compute instances create my-spot-vm \
    --preemptible \
    --machine-type=e2-standard-2 \
    --metadata-from-file=startup-script=startup.sh \
    --zone=us-central1-a
```

### Spot Instance Best Practices
```bash
# Handle preemption gracefully
#!/bin/bash
# startup-script.sh

# Install shutdown handler
cat > /etc/systemd/system/preemption-handler.service << EOF
[Unit]
Description=Preemption Handler
After=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/true
ExecStop=/opt/preemption-handler.sh
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
EOF

# Create handler script
cat > /opt/preemption-handler.sh << 'EOF'
#!/bin/bash
echo "Instance is being preempted" >> /var/log/preemption.log
# Save work, upload to Cloud Storage, etc.
gsutil cp /tmp/work-in-progress gs://my-bucket/
EOF

chmod +x /opt/preemption-handler.sh
systemctl enable preemption-handler.service
systemctl start preemption-handler.service
```

### Spot Instance Use Cases
- **Batch Processing**: Data processing jobs
- **CI/CD**: Build and test environments
- **Machine Learning**: Training workloads
- **Rendering**: Video and image processing
- **Scientific Computing**: Research workloads

## 💡 Cost Optimization Strategies

### Right-Sizing
```bash
# Monitor resource utilization
gcloud compute instances list \
    --format="table(name,machineType,status)"

# Resize instance (requires stopping first)
gcloud compute instances stop my-vm --zone=us-central1-a
gcloud compute instances set-machine-type my-vm \
    --machine-type=e2-medium \
    --zone=us-central1-a
gcloud compute instances start my-vm --zone=us-central1-a
```

### Committed Use Discounts
```bash
# Purchase committed use discount
gcloud compute commitments create my-commitment \
    --plan=12-month \
    --resources=vcpu=100,memory=400GB \
    --region=us-central1

# View available commitments
gcloud compute commitments list
```

### Instance Scheduling
```bash
# Create instance schedule
gcloud compute resource-policies create instance-schedule my-schedule \
    --region=us-central1 \
    --vm-start-schedule="0 9 * * MON-FRI" \
    --vm-stop-schedule="0 17 * * MON-FRI" \
    --timezone="America/New_York"

# Apply schedule to instance
gcloud compute instances add-resource-policies my-vm \
    --resource-policies=my-schedule \
    --zone=us-central1-a
```

### Storage Optimization
```bash
# Use appropriate disk types
# Standard for sequential I/O
gcloud compute disks create my-disk \
    --size=100GB \
    --type=pd-standard \
    --zone=us-central1-a

# SSD for random I/O
gcloud compute disks create my-ssd-disk \
    --size=50GB \
    --type=pd-ssd \
    --zone=us-central1-a

# Balanced for general use
gcloud compute disks create my-balanced-disk \
    --size=100GB \
    --type=pd-balanced \
    --zone=us-central1-a
```

## 📊 Cost Monitoring and Analysis

### Billing Reports
```bash
# Export billing data to BigQuery
gcloud billing accounts list
gcloud billing accounts get-iam-policy BILLING_ACCOUNT_ID

# Set up budget alerts
gcloud billing budgets create \
    --billing-account=BILLING_ACCOUNT_ID \
    --display-name="Compute Engine Budget" \
    --budget-amount=1000USD \
    --threshold-rules-percent=50,90,100
```

### Cost Analysis Queries
```sql
-- BigQuery query for Compute Engine costs
SELECT
  service.description as service,
  sku.description as sku,
  location.location as location,
  SUM(cost) as total_cost,
  SUM(usage.amount) as total_usage
FROM `project.dataset.gcp_billing_export_v1_BILLING_ACCOUNT_ID`
WHERE service.description = 'Compute Engine'
  AND usage_start_time >= '2024-01-01'
GROUP BY service, sku, location
ORDER BY total_cost DESC
```

### Cost Optimization Tools
```bash
# Use Cloud Asset Inventory
gcloud asset search-all-resources \
    --asset-types=compute.googleapis.com/Instance \
    --format="table(name,location,additionalAttributes.machineType)"

# Analyze idle resources
gcloud compute instances list \
    --filter="status:TERMINATED" \
    --format="table(name,zone,status,creationTimestamp)"
```

## 🎯 Best Practices

### Pricing Strategy
- Use on-demand for unpredictable workloads
- Leverage sustained use discounts for consistent usage
- Use spot instances for fault-tolerant batch jobs
- Consider committed use discounts for predictable workloads

### Cost Management
- Implement proper resource tagging
- Set up billing alerts and budgets
- Regular review of resource utilization
- Automate instance scheduling for dev/test environments

### Optimization Techniques
- Right-size instances based on actual usage
- Use appropriate storage types for workloads
- Implement auto-scaling for variable loads
- Regular cleanup of unused resources

### Monitoring and Reporting
- Export billing data to BigQuery for analysis
- Create custom dashboards for cost visibility
- Set up automated cost anomaly detection
- Regular cost optimization reviews