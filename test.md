GCP – MIND MAP STYLE NOTES
🧠 1. GCP CORE CONCEPTS
GCP
├── Resource Hierarchy
│   ├── Organization
│   ├── Folder
│   ├── Project
│   └── Resource
│
├── Infrastructure
│   ├── Region
│   ├── Zone
│   └── Global Network
│
├── Identity & Billing
│   ├── Billing Account
│   ├── IAM
│   └── Service Account
│
└── Shared Responsibility
    ├── Google → Infra, DC, Network
    └── User → App, Data, IAM

🧠 2. COMPUTE – COMPUTE ENGINE
Compute Engine
├── VM Instance
│   ├── Machine Type
│   │   ├── E2 (General)
│   │   ├── N2 (Balanced)
│   │   ├── C2 (Compute)
│   │   └── Custom
│   ├── Boot Disk
│   ├── Persistent Disk
│   └── Metadata / Startup Script
│
├── Pricing
│   ├── On-Demand
│   ├── Sustained Use
│   └── Spot (Preemptible)
│
└── Access
    ├── OS Login
    └── SSH via IAM

🧠 3. NETWORKING – VPC
VPC
├── Global VPC
│
├── Subnet
│   ├── Regional
│   ├── Primary IP Range
│   └── Secondary IP Range (GKE)
│
├── Routing
│   ├── Routes
│   ├── Internet Gateway (Default)
│   └── Cloud NAT
│
├── Security
│   ├── Firewall Rules (Stateful)
│   └── Hierarchical Firewall
│
└── Connectivity
    ├── VPC Peering
    ├── Shared VPC
    └── VPN / Interconnect

🧠 4. STORAGE – CLOUD STORAGE
Cloud Storage
├── Bucket
│   ├── Object
│   └── Folder (Logical)
│
├── Storage Class
│   ├── Standard
│   ├── Nearline
│   ├── Coldline
│   └── Archive
│
├── Features
│   ├── Versioning
│   ├── Lifecycle Rule
│   ├── Encryption (Default)
│   └── Static Website
│
└── Access Control
    ├── Uniform Access
    └── IAM Policy

🧠 5. DATABASE SERVICES
Database
├── Cloud SQL
│   ├── MySQL
│   ├── PostgreSQL
│   └── SQL Server
│
├── Cloud Spanner
│   ├── Global SQL
│   └── Strong Consistency
│
├── Firestore
│   ├── NoSQL
│   └── Document Store
│
├── Bigtable
│   ├── Wide Column
│   └── Low Latency
│
└── BigQuery
    ├── Data Warehouse
    └── Serverless Analytics

🧠 6. IAM & SECURITY
IAM
├── Identity
│   ├── User
│   ├── Group
│   └── Service Account
│
├── Role
│   ├── Primitive
│   ├── Predefined
│   └── Custom
│
├── Policy
│   └── Resource-Level Binding
│
└── Security
    ├── Workload Identity
    ├── IAM Conditions
    └── Least Privilege

🧠 7. CONTAINERS – GKE & ARTIFACT REGISTRY
Containers
├── GKE
│   ├── Control Plane (Google)
│   ├── Node Pool
│   ├── Autopilot Mode
│   └── Auto Scaling
│
├── Artifact Registry
│   ├── Docker Images
│   └── Helm Charts
│
└── Security
    ├── Workload Identity
    └── IAM Integration

🧠 8. LOAD BALANCING
Load Balancer
├── HTTP(S) LB
│   ├── Global
│   └── URL Based Routing
│
├── TCP/UDP LB
│   ├── Regional
│   └── High Performance
│
└── Internal LB
    └── Private Traffic

🧠 9. DNS – CLOUD DNS
Cloud DNS
├── Managed Zone
│   ├── Public
│   └── Private
│
├── Record Set
│   ├── A
│   ├── CNAME
│   └── TXT
│
└── Advanced
    ├── DNS Peering
    └── DNS Forwarding

🧠 10. AUTO SCALING
Auto Scaling
├── MIG (Managed Instance Group)
│   ├── Min / Max
│   └── Health Check
│
├── Policy
│   ├── CPU Based
│   ├── Load Based
│   └── Predictive
│
└── Kubernetes
    ├── HPA
    ├── VPA
    └── Autopilot

🧠 11. SERVERLESS & EVENTS
Serverless
├── Cloud Functions
│   ├── Event Driven
│   └── Short Tasks
│
├── Cloud Run
│   ├── Container Based
│   └── Fully Managed
│
├── Messaging
│   ├── Pub/Sub
│   └── Eventarc
│
└── Monitoring
    ├── Cloud Logging
    ├── Cloud Monitoring
    └── Trace

🧠 12. REAL-TIME FLOW (ONE LINE MIND MAP)
User → Cloud DNS → HTTP LB → GKE / Compute Engine → Cloud SQL
                   ↓
             Cloud Storage → Logging → Pub/Sub