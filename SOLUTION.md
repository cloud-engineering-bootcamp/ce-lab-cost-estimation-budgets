# AWS Cost Management Lab — SOLUTION.md


**Region:** US East (N. Virginia)  
**Date:** February 2026

---

## 1. Cost Estimates

### Scenario 1 — Baseline Estimate

| Service | Configuration | Monthly Cost (est.) |
|---|---|---|
| EC2 t3.medium | On-Demand, Linux, 730 hrs/month | ~$30.37 |
| RDS db.t3.micro | MySQL, Single-AZ, 20GB GP SSD, 730 hrs | ~$15.00 |
| S3 Standard | 100GB storage, 10K PUT, 100K GET | ~$2.30 |
| Data Transfer | 500GB outbound | ~$45.00 |
| **Total** | | **~$92.67/month** |

> 📎 Scenario 1 Public Link: *(paste your calculator.aws link here)*

---

### Scenario 2 — Optimized Estimate

| Service | Configuration | Monthly Cost (est.) |
|---|---|---|
| EC2 t3.small | On-Demand, Linux, ~260 hrs/month (business hours) | ~$5.47 |
| RDS db.t3.micro | Same as Scenario 1 | ~$15.00 |
| S3 Intelligent-Tiering | 100GB storage, 10K PUT, 100K GET | ~$2.30 |
| Data Transfer | 500GB outbound | ~$45.00 |
| **Total** | | **~$67.77/month** |

> 📎 Scenario 2 Public Link: *(paste your calculator.aws link here)*

---

### Cost Comparison Table

| Category | Scenario 1 (Baseline) | Scenario 2 (Optimized) | Difference |
|---|---|---|---|
| EC2 | ~$30.37 | ~$5.47 | -$24.90 |
| RDS | ~$15.00 | ~$15.00 | $0.00 |
| S3 | ~$2.30 | ~$2.30 | $0.00 |
| Data Transfer | ~$45.00 | ~$45.00 | $0.00 |
| **Total** | **~$92.67** | **~$67.77** | **-$24.90** |

**Savings: ~$24.90/month (~27% reduction)**

---

## 2. Screenshots

| Screenshot | Description |
|---|---|
| `billing-alarm-config.png` | CloudWatch billing alarm set to $10 threshold |
| `cost-explorer-by-service.png` | Cost breakdown grouped by AWS service |
| `cost-forecast.png` | Forecasted costs for next 30 days |
| `scenario1-estimate.png` | AWS Pricing Calculator — Baseline |
| `scenario2-estimate.png` | AWS Pricing Calculator — Optimized |

---

## 3. Analysis Questions

### Q1: What service is the most expensive in Scenario 1?

**Data Transfer** is the most expensive service at approximately **$45.00/month** for 500GB of outbound data transfer. This is a commonly overlooked cost — AWS charges for data leaving its network (egress), and at scale this becomes a significant budget item.

EC2 comes second at ~$30.37/month for a t3.medium running 24/7.

---

### Q2: How much did you save in Scenario 2? What is the percentage savings?

| | Amount |
|---|---|
| Scenario 1 Total | ~$92.67/month |
| Scenario 2 Total | ~$67.77/month |
| **Monthly Savings** | **~$24.90** |
| **Annual Savings** | **~$298.80** |
| **Percentage Saved** | **~26.9%** |

The savings came entirely from downsizing the EC2 instance (t3.medium → t3.small) and limiting runtime to business hours only (730 hrs → ~260 hrs/month).

---

### Q3: What are the trade-offs of running EC2 only during business hours?

**Benefits:**
- Significant cost reduction (~73% reduction in EC2 hours)
- Good fit for internal tools, dev/test environments, back-office apps

**Trade-offs:**
- Application is **unavailable outside business hours** (evenings, weekends, holidays)
- Not suitable for **public-facing websites** with 24/7 user traffic
- Requires automation to start/stop instances (e.g., AWS Lambda + EventBridge scheduler)
- Risk of data loss if processes are interrupted at shutdown

**When this is appropriate:**
- Internal company dashboards
- Developer/staging environments
- Batch processing jobs with defined schedules
- Admin tools used only during work hours

---

### Q4: If your website has unpredictable traffic, which pricing model would you use and why?

**Recommended approach: On-Demand + Auto Scaling Group**

For unpredictable traffic, the best strategy combines:

- **On-Demand Instances** as the baseline — no upfront commitment, pay only for what you use
- **Auto Scaling Group** — automatically adds/removes EC2 instances based on CPU or request load
- **Application Load Balancer** — distributes traffic across instances

**Optional enhancement:** Use **Spot Instances** for non-critical background tasks (up to 90% cheaper), while keeping On-Demand for the web tier to ensure availability.

**Why not Reserved Instances?** Reserved Instances require a 1–3 year commitment, which is only cost-effective when you have *predictable, steady-state* workloads — not unpredictable traffic patterns.

---

### Q5: How would you further optimize costs without impacting performance?

| Optimization | Estimated Saving | Impact on Performance |
|---|---|---|
| Use **CloudFront CDN** | Reduces outbound data transfer costs by caching at edge | Improves performance (faster load times) |
| **Reserved Instance** for RDS (1-year) | ~40% saving on RDS | No impact |
| **S3 Lifecycle Policies** | Move old objects to Glacier after 90 days | No impact on active data |
| **Right-sizing EC2** | Downsize if CPU consistently < 20% | Monitor with CloudWatch first |
| **Savings Plans** (1-year, no upfront) | ~20–40% on EC2 | No impact |
| Enable **S3 Intelligent-Tiering** | Auto-moves infrequent data to cheaper tier | No impact |
| Use **RDS Snapshot** instead of always-on for dev DB | Eliminates dev DB cost entirely | Dev DB only restored when needed |

**Priority order:**
1. CloudFront — reduces the biggest cost (data transfer) while improving UX
2. RDS Reserved Instance — steady workload, safe to commit
3. S3 Lifecycle Policies — easy win, no risk
4. Savings Plan for EC2 — after 2–3 months of usage data

---

## 4. Key Takeaways

- **Data transfer is often the hidden cost driver** — always account for egress when estimating
- **Right-sizing matters more than pricing model** — a smaller instance running 24/7 can be cheaper than a larger one on a schedule
- **Billing alarms are essential** — always set a $10 alarm on new/test accounts to avoid surprise bills
- **Cost Explorer + AWS Budgets** should be reviewed weekly during active development
- **S3 Intelligent-Tiering** is a safe default for any bucket where access patterns are unknown

---

*Generated for AWS Cloud Engineering Bootcamp — Cost Management Lab*
