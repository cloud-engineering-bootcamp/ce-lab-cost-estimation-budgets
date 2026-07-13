# Lab Solution
Name : Adnan Nooruddin


**1. Cost Estimates:**
- Scenario 1 estimate : https://calculator.aws/#/estimate?id=e22123ff67bd547785ed2d1c475ee031859c0ae5
- Scenario 2 (optimized) estimate : https://calculator.aws/#/estimate?id=33477a203d088d21fe43fe9a412a3e0417b330a3
| Component | Scenario 1             | Scenario 2             |
| --------- | ---------------------- | ---------------------- |
| EC2       | t3.medium              | t3.small               |
| Database  | db.t3.micro SQL Server | db.t3.micro SQL Server |
| Storage   | S3 Standard            | S3 Intelligent-Tiering |
| Region    | US East (N. Virginia)  | US East (N. Virginia)  |


**2. Screenshots:**
- ![Billing alarm configuration](screenshots/alarm-configuration.png)
- ![Cost Explorer views](screenshots/cost-explorer-view.png)

**3. Analysis:**
Answer these questions:

- **What service is the most expensive in Scenario 1?**
The most expensive service in Scenario 1 is Amazon RDS for SQL Server, costing $58.51 per month. It is more expensive than the EC2 instance ($40.37/month) and S3 ($2.39/month), mainly because it includes SQL Server licensing.

- **How much money did you save in Scenario 2? What percentage savings?**
Scenario 1 Monthly Cost: $101.27
Scenario 2 Monthly Cost: $86.10
Monthly Savings: $15.17
Annual Savings: $182.0
	​
Scenario 2 saves approximately 15% compared to Scenario 1.

- **What are the trade-offs of running the EC2 instance only during business hours?**
unning the EC2 instance only during business hours reduces AWS costs because you pay for fewer compute hours. However, the website or application will be unavailable outside business hours, making this approach unsuitable for public-facing services that require 24/7 availability. It is most appropriate for development, testing, or internal business applications.

- **If your website has unpredictable traffic, which pricing model would you use and why?**
I would use On-Demand Instances with Auto Scaling. This pricing model allows resources to scale up during traffic spikes and scale down during periods of low demand. It provides flexibility, avoids paying for unused capacity, and ensures the website remains available during unexpected increases in traffic.

- **How would you further optimize costs without impacting performance?**
I would:
Use Auto Scaling to match capacity with demand.
Purchase Savings Plans or Reserved Instances for predictable workloads.
Enable S3 Intelligent-Tiering for automatic storage cost optimization.
Use Amazon CloudFront to reduce bandwidth costs and improve website performance.
Monitor spending with AWS Cost Explorer and AWS Budgets to identify and eliminate unused resources.

These optimizations reduce costs while maintaining application performance and availability.
