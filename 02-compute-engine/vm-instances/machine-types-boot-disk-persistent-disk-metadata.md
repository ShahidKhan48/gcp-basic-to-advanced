# VM Instances - Machine Types, Boot Disk, Persistent Disk & Metadata

## 🖥️ Compute Engine VM Instances

### What are VM Instances?
- **Definition**: Virtual machines running on Google's infrastructure
- **Purpose**: Provide scalable compute resources for applications
- **Features**: Customizable machine types, persistent storage, networking
- **Management**: Full control over operating system and applications

## ⚙️ Machine Types

### Machine Type Categories

#### E2 Series (General Purpose)
- **Use Cases**: General workloads, web servers, small databases
- **Features**: Cost-effective, balanced CPU and memory
- **CPU**: Intel or AMD processors
- **Memory**: 0.5 to 8 GB per vCPU

```bash
# E2 machine types
e2-micro     # 2 vCPUs, 1 GB RAM (shared-core)
e2-small     # 2 vCPUs, 2 GB RAM (shared-core)
e2-medium    # 2 vCPUs, 4 GB RAM (shared-core)
e2-standard-2  # 2 vCPUs, 8 GB RAM
e2-standard-4  # 4 vCPUs, 16 GB RAM
e2-standard-8  # 8 vCPUs, 32 GB RAM
```

#### N2 Series (Balanced)
- **Use Cases**: Balanced workloads, web serving, databases
- **Features**: Intel Cascade Lake processors
- **CPU**: Up to 80 vCPUs
- **Memory**: 0.5 to 8 GB per vCPU

```bash
# N2 machine types
n2-standard-2   # 2 vCPUs, 8 GB RAM
n2-standard-4   # 4 vCPUs, 16 GB RAM
n2-standard-8   # 8 vCPUs, 32 GB RAM
n2-highmem-2    # 2 vCPUs, 16 GB RAM
n2-highmem-4    # 4 vCPUs, 32 GB RAM
n2-highcpu-16   # 16 vCPUs, 16 GB RAM
```

#### C2 Series (Compute Optimized)
- **Use Cases**: CPU-intensive workloads, gaming, scientific computing
- **Features**: Intel Cascade Lake processors, high CPU performance
- **CPU**: Up to 60 vCPUs
- **Memory**: 4 GB per vCPU

```bash
# C2 machine types
c2-standard-4   # 4 vCPUs, 16 GB RAM
c2-standard-8   # 8 vCPUs, 32 GB RAM
c2-standard-16  # 16 vCPUs, 64 GB RAM
c2-standard-30  # 30 vCPUs, 120 GB RAM
```

#### Custom Machine Types
- **Purpose**: Tailor CPU and memory to specific needs
- **Flexibility**: Choose exact vCPU and memory configuration
- **Cost**: Pay only for what you need
- **Limitations**: Must follow Google's ratios

```bash
# Create custom machine type
gcloud compute instances create my-custom-vm \
    --custom-cpu=6 \
    --custom-memory=20GB \
    --zone=us-central1-a

# Custom machine type naming
custom-6-20480  # 6 vCPUs, 20 GB RAM (20480 MB)
```

### Machine Type Selection
```bash
# List available machine types
gcloud compute machine-types list --zones=us-central1-a

# Get machine type details
gcloud compute machine-types describe n2-standard-4 \
    --zone=us-central1-a

# Create VM with specific machine type
gcloud compute instances create my-vm \
    --machine-type=n2-standard-4 \
    --zone=us-central1-a
```

## 💾 Boot Disk

### What is a Boot Disk?
- **Definition**: Primary disk containing the operating system
- **Purpose**: Store OS and boot the VM instance
- **Types**: Standard persistent disk, SSD persistent disk
- **Size**: Minimum 10 GB, customizable

### Boot Disk Configuration
```bash
# Create VM with custom boot disk
gcloud compute instances create my-vm \
    --boot-disk-size=50GB \
    --boot-disk-type=pd-ssd \
    --image-family=ubuntu-2004-lts \
    --image-project=ubuntu-os-cloud \
    --zone=us-central1-a
```

### Boot Disk Images
```bash
# List available images
gcloud compute images list

# List image families
gcloud compute images list --filter="family:ubuntu-2004-lts"

# Common image families
ubuntu-2004-lts     # Ubuntu 20.04 LTS
ubuntu-2204-lts     # Ubuntu 22.04 LTS
debian-11           # Debian 11
centos-7            # CentOS 7
windows-2019        # Windows Server 2019
```

### Custom Images
```bash
# Create custom image from existing disk
gcloud compute images create my-custom-image \
    --source-disk=my-vm \
    --source-disk-zone=us-central1-a

# Create VM from custom image
gcloud compute instances create new-vm \
    --image=my-custom-image \
    --zone=us-central1-a
```

## 💿 Persistent Disk

### What are Persistent Disks?
- **Definition**: Durable block storage for VM instances
- **Purpose**: Store data that persists beyond VM lifecycle
- **Types**: Standard (HDD), SSD, Balanced, Extreme
- **Features**: Snapshots, encryption, regional replication

### Persistent Disk Types
```bash
# Standard Persistent Disk (pd-standard)
- Use Case: Sequential I/O, backup storage
- Performance: Up to 240 IOPS per GB
- Cost: Lowest cost option

# SSD Persistent Disk (pd-ssd)
- Use Case: Random I/O, databases
- Performance: Up to 30 IOPS per GB
- Cost: Higher than standard

# Balanced Persistent Disk (pd-balanced)
- Use Case: General purpose workloads
- Performance: Up to 6 IOPS per GB
- Cost: Between standard and SSD

# Extreme Persistent Disk (pd-extreme)
- Use Case: High-performance databases
- Performance: Up to 100,000 IOPS
- Cost: Highest performance and cost
```

### Persistent Disk Management
```bash
# Create persistent disk
gcloud compute disks create my-disk \
    --size=100GB \
    --type=pd-ssd \
    --zone=us-central1-a

# Attach disk to VM
gcloud compute instances attach-disk my-vm \
    --disk=my-disk \
    --zone=us-central1-a

# Create VM with additional disk
gcloud compute instances create my-vm \
    --disk=name=my-disk,mode=rw,boot=no \
    --zone=us-central1-a
```

### Regional Persistent Disks
```bash
# Create regional persistent disk
gcloud compute disks create my-regional-disk \
    --size=100GB \
    --region=us-central1 \
    --type=pd-ssd

# Benefits of regional disks
- Replicated across zones in region
- Higher availability
- Can be attached to VMs in any zone in region
```

## 📝 Metadata and Startup Scripts

### What is Metadata?
- **Definition**: Key-value pairs associated with VM instances
- **Purpose**: Store configuration data and scripts
- **Access**: Available to applications running on the VM
- **Scope**: Project-wide or instance-specific

### Instance Metadata
```bash
# Set metadata during VM creation
gcloud compute instances create my-vm \
    --metadata=environment=production,team=backend \
    --zone=us-central1-a

# Add metadata to existing VM
gcloud compute instances add-metadata my-vm \
    --metadata=version=1.2.3 \
    --zone=us-central1-a

# Access metadata from within VM
curl "http://metadata.google.internal/computeMetadata/v1/instance/attributes/environment" \
    -H "Metadata-Flavor: Google"
```

### Startup Scripts
```bash
# Startup script from file
gcloud compute instances create my-vm \
    --metadata-from-file=startup-script=startup.sh \
    --zone=us-central1-a

# Inline startup script
gcloud compute instances create my-vm \
    --metadata=startup-script='#!/bin/bash
    apt-get update
    apt-get install -y nginx
    systemctl start nginx' \
    --zone=us-central1-a
```

### Startup Script Example
```bash
#!/bin/bash
# startup.sh

# Update system
apt-get update

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Install application
git clone https://github.com/mycompany/myapp.git
cd myapp
docker build -t myapp .
docker run -d -p 80:8080 myapp

# Configure monitoring
curl -sSO https://dl.google.com/cloudagents/add-logging-agent-repo.sh
sudo bash add-logging-agent-repo.sh
sudo apt-get update
sudo apt-get install -y google-fluentd
```

### Shutdown Scripts
```bash
# Shutdown script
gcloud compute instances create my-vm \
    --metadata-from-file=shutdown-script=shutdown.sh \
    --zone=us-central1-a

# Example shutdown script
#!/bin/bash
# shutdown.sh
echo "VM is shutting down" >> /var/log/shutdown.log
docker stop $(docker ps -q)
```

## 🔧 VM Instance Management

### Instance Lifecycle
```bash
# Create instance
gcloud compute instances create my-vm \
    --machine-type=e2-medium \
    --zone=us-central1-a

# Start instance
gcloud compute instances start my-vm --zone=us-central1-a

# Stop instance
gcloud compute instances stop my-vm --zone=us-central1-a

# Reset instance
gcloud compute instances reset my-vm --zone=us-central1-a

# Delete instance
gcloud compute instances delete my-vm --zone=us-central1-a
```

### Instance Templates
```bash
# Create instance template
gcloud compute instance-templates create my-template \
    --machine-type=e2-medium \
    --image-family=ubuntu-2004-lts \
    --image-project=ubuntu-os-cloud \
    --boot-disk-size=20GB \
    --boot-disk-type=pd-standard

# Create instance from template
gcloud compute instances create my-vm \
    --source-instance-template=my-template \
    --zone=us-central1-a
```

### Live Migration
- **Purpose**: Move running VMs to different physical hosts
- **Benefits**: No downtime during maintenance
- **Automatic**: Enabled by default for most machine types
- **Control**: Can be disabled if needed

```bash
# Set maintenance policy
gcloud compute instances create my-vm \
    --maintenance-policy=MIGRATE \
    --zone=us-central1-a

# Disable live migration
gcloud compute instances create my-vm \
    --maintenance-policy=TERMINATE \
    --zone=us-central1-a
```

## 🎯 Best Practices

### Machine Type Selection
- Choose appropriate machine type for workload
- Use custom machine types for specific requirements
- Consider sustained use discounts for long-running VMs
- Monitor CPU and memory utilization

### Storage Configuration
- Use SSD persistent disks for performance-critical applications
- Implement regular snapshots for backup
- Consider regional persistent disks for high availability
- Right-size disk capacity to avoid waste

### Metadata and Scripts
- Use startup scripts for automated configuration
- Store sensitive data in Secret Manager, not metadata
- Implement proper error handling in scripts
- Use shutdown scripts for graceful application termination

### Security and Access
- Use minimal required machine types
- Implement proper firewall rules
- Use service accounts for application authentication
- Regular security updates and patching