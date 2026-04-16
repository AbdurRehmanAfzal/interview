# Cloud Architecture Quick Reference Guide
**AWS vs Azure vs GCP, Services, Patterns, and PwC Decision Framework**

---

## 🎯 QUICK CLOUD COMPARISON

| Feature | AWS | Azure | GCP |
|---------|-----|-------|-----|
| **Market Share** | 32% | 23% | 11% |
| **Best For** | Flexibility | Enterprise | Analytics |
| **For PwC** | Scale-ups | Primary | Data-heavy |
| **Pricing** | Standard | Standard | 10-20% cheaper |
| **Enterprise** | Growing | Strong | Growing |
| **Data/AI** | Good | Good | Best ✓✓ |
| **Learning Curve** | Steep | Medium | Easy |
| **Services** | 200+ | 200+ | 150+ |
| **Global Regions** | 30+ | 60+ | 40+ |

---

## 🏗️ CLOUD SERVICES QUICK REFERENCE

### Compute Options

```
Type          Speed to      Cost        When to Use
            Launch
──────────────────────────────────────────────────────
VMs           Slow         Medium      Full control needed
Containers    Medium       Medium      Microservices
Kubernetes    Medium       High        Complex scaling
Serverless    Fast         Low/var     APIs, short jobs
App Service   Fast         Medium      Web apps
```

### Storage Options

```
Service           Latency    Cost/GB    Use Case
────────────────────────────────────────────────────
Object (S3)       Medium     $0.02      Documents, images
Block (EBS)       Fast       $0.10      VM storage
File (EFS)        Medium     $0.30      Shared access
Archive           Slow       $0.004     Long-term backup
```

### Database Options

```
Type              Scale      Cost        Use Case
────────────────────────────────────────────────────
SQL (RDS)         Millions   $50-500     Structured data
NoSQL (DDB)       Unlimited  $25-1000    Flexible schema
Data Warehouse    Billions   $200-5000   Analytics
Graph (Cosmos)    Millions   $100-1000   Relationships
```

---

## 📊 ARCHITECTURE PATTERNS

### Pattern 1: Scalable Document Processing (PwC Use)

```
Input → Queue → Workers → Database → Output
  ↓      ↓        ↓          ↓         ↓
 API   Decouple Scale    Store    Serve
```

**Why This Works**:
- ✓ Async (users don't wait)
- ✓ Scalable (workers auto-scale)
- ✓ Reliable (messages never lost)
- ✓ Observable (each stage monitored)

**Technologies**:
- Azure App Service (input)
- Azure Service Bus (queue)
- Container Instances (workers)
- SQL Database (storage)

---

### Pattern 2: Real-Time Monitoring

```
Stream → Analytics → Rules → Alerts → Actions
  ↓        ↓          ↓        ↓        ↓
Real-time Process  Check   Notify   Human/Auto
```

**Why This Works**:
- ✓ Real-time detection
- ✓ Automated responses
- ✓ Human for exceptions
- ✓ Audit trail

**Technologies**:
- Azure Event Hubs (stream)
- Azure Stream Analytics (process)
- Alert rules (check)
- Service Bus (distribute)

---

## 💰 COST OPTIMIZATION CHECKLIST

- [ ] Use reserved instances (30-50% savings)
- [ ] Right-size resources (monitor actual usage)
- [ ] Tiered storage (hot/cool/archive)
- [ ] Spot instances for batch jobs
- [ ] Turn off dev/test resources overnight
- [ ] Use managed services (reduce operations cost)
- [ ] Consolidate compute (fewer larger instances)

**Typical Savings**: 30-50% with optimization

---

## 🔐 SECURITY CHECKLIST

- [ ] VPC/Network isolation
- [ ] Encryption in transit (HTTPS)
- [ ] Encryption at rest (storage)
- [ ] IAM roles (not passwords)
- [ ] MFA for humans
- [ ] Audit logging (all access)
- [ ] Backup & recovery tested
- [ ] Compliance certs (SOC2, ISO27001)

---

## 🚀 MIGRATION STRATEGY

**Phase 1**: Assess (What's there?)
**Phase 2**: Pilot (Prove it works)
**Phase 3**: Replatform (Use managed services)
**Phase 4**: Production (Critical systems)
**Phase 5**: Optimize (Ongoing)

**Duration**: 3-6 months typical
**Cost**: $200k-1M+ depending on scale

---

## 🎤 INTERVIEW ANSWER TEMPLATES

### "Design System for 1M Documents"

1. **Understand**: Ask clarifying questions
2. **Design**: Async architecture (input → queue → workers)
3. **Services**: Azure App Service, Service Bus, Containers
4. **Storage**: Blob (documents) + SQL (metadata)
5. **Scale**: Auto-scale workers 1-1000
6. **Cost**: $2-5k/month

---

### "AWS vs Azure vs GCP?"

**AWS**: Most flexible, best for startups
**Azure**: Best for enterprises (Microsoft integration)
**GCP**: Best for analytics (BigQuery)

**For PwC**: Azure primary, GCP for data

---

### "How to Ensure 99.99% Uptime?"

1. Multi-region (failover if one down)
2. Load balancing (if one instance fails)
3. Database replication (no data loss)
4. Monitoring (detect failures fast)
5. Backup & recovery (data protection)

**Cost**: 2-3x single region

---

## 🔑 KEY NUMBERS TO REMEMBER

| Metric | Value |
|--------|-------|
| 99.9% uptime | 43 min/month down |
| 99.99% uptime | 4 min/month down |
| Reserved instances | 30-50% discount |
| Spot instances | 70% discount |
| Data egress | $0.12/GB |
| Storage cold tier | 80% cheaper |
| Global data transfer | 10% of total cost |

---

## 📱 CLOUD PROVIDER QUICK LINKS

**Azure Services** (PwC primary):
- App Service (web apps)
- Container Instances (scalable jobs)
- SQL Database (structured data)
- Cosmos DB (NoSQL)
- Blob Storage (documents)
- Synapse (analytics)

**AWS Services** (flexibility):
- EC2 (VMs)
- Lambda (serverless)
- S3 (storage)
- RDS (managed database)
- Redshift (data warehouse)

**GCP Services** (analytics):
- Cloud Run (apps)
- BigQuery (data warehouse) ✓✓
- Cloud SQL (database)
- Cloud Storage (files)
- Vertex AI (ML)

---

## 🎯 DECISION FLOWCHART

```
Choosing Cloud Platform

Q1: Using Microsoft products?
    YES → Azure (Office integration)
    NO  → Q2

Q2: Heavy analytics/ML?
    YES → GCP (BigQuery, Vertex AI)
    NO  → Q3

Q3: Maximum flexibility needed?
    YES → AWS (most services)
    NO  → Q4

Q4: Cost optimization critical?
    YES → GCP (cheapest)
    NO  → Azure (safe choice)
```

---

## 📚 HOW THIS CONNECTS

**To Django & Databases**:
- Azure SQL Database (managed PostgreSQL)
- Cosmos DB (store embeddings)
- Synapse (analytics)

**To GenAI Systems**:
- OpenAI integration (API calls)
- Cognitive Services (document AI)
- Azure Search (RAG vectors)

**To Senior Engineer Role**:
- Cloud = strategic decision (ROI, risk)
- Multi-region = resilience
- Managed services = operational efficiency

**To Python Internals**:
- Docker containers (Python environment)
- Lambda functions (serverless Python)
- App Service (FastAPI apps)

---

## ✅ PRE-INTERVIEW CHECKLIST

Know:
- [ ] Three major cloud providers (AWS, Azure, GCP)
- [ ] When to use each (strengths/weaknesses)
- [ ] Basic services (compute, storage, database)
- [ ] Scaling pattern (1M documents)
- [ ] Cost optimization (reserved, tiered)
- [ ] High availability (99.99% uptime)
- [ ] Security (encryption, access control)

Practice:
- [ ] Design 1M document system
- [ ] Explain AWS vs Azure vs GCP
- [ ] Cost estimate for application
- [ ] Migration strategy
- [ ] Disaster recovery plan

---

## 🎬 WHAT TO SAY IN INTERVIEW

**Opening Statement**:
"I'm familiar with all three major clouds. Azure is my primary (PwC partnership), but I can architect on AWS for flexibility or GCP for analytics. For this PwC audit system, I'd recommend Azure because of enterprise integration and compliance features."

**On Architecture**:
"For processing 1M documents, I'd use an async architecture: upload API → message queue → scalable workers → database. This handles spikes without code changes, costs scale with usage, and everything's auditable for compliance."

**On Cost**:
"Cloud costs scale with usage, but you can optimize 30-50%: reserved instances, right-sizing, storage tiering. For this project, I estimate $2-5k/month, with potential 40% savings through optimization."

**On High Availability**:
"99.99% uptime requires multi-region, load balancing, and automated failover. First region fails, traffic automatically goes to second. Costs about 2x single region but worth it for critical systems."

---

**Study Time**: 2-3 hours for complete understanding

**Practice**: Design 3 different systems (document processing, real-time monitoring, analytics)

**Memorize**: Three clouds comparison + decision matrix

**You're Ready! 🚀**
