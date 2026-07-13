# Lab Solution M1.04 - Cloud Cost Estimation and Budgets
Name:Faramarz Karamizadeh

GitHub Username:f-karamizadeh


Link to Scenario 1 (baseline) estimate:
https://calculator.aws/#/estimate?id=0a407388ef3fa6c53b2392ab135f419bc0eb2357

Link to Scenario 2 (optimized) estimate:
https://calculator.aws/#/estimate?id=b1ccc4c79d3f40c72131b48391c8d1ed58fd3494



Comparison table showing cost differences:
# AWS Cost Comparison & Analysis

I have analyzed and compared both AWS estimates based on our architecture requirements. Below is the side-by-side comparison formatted for easy review.

### Side-by-Side Cost Comparison Table

| Service / Resource | Estimate 1 (24/7 - t3.medium) | Estimate 2 (Optimized-Business Hours - t3.small) | Cost Difference / Change |
| :--- | :--- | :--- | :--- |
| **Amazon EC2** <br>*(Compute + Traffic)* | **$75.37** <br>• `t3.medium`<br>• 24/7 (730 hrs/month)<br>• 500 GB Internet Outbound | **$50.42** <br>• `t3.small`<br>• Mon-Fri, 12 hrs/day<br>• 500 GB Internet Outbound | **-$24.95** <br>*(Compute hours are heavily reduced, but the $44.10 data transfer cost remains fixed in both).* |
| **Amazon RDS for MySQL** <br>*(Database)* | **$23.91** <br>• `db.t3.micro` (730 hrs)<br>• **100 GB** gp2 Storage<br>• Single-AZ | **$14.71** <br>• `db.t3.micro` (730 hrs)<br>• **20 GB** gp2 Storage<br>• Single-AZ | **-$9.20** <br>*(Database instance runs 24/7 in both, but storage was optimized from 100 GB to 20 GB).* |
| **Amazon S3** <br>*(Storage)* | **$2.39** <br>• **100 GB** Standard Storage<br>• API requests included | **$0.00** <br>• Intelligent-Tiering (INT)<br>• Minimal/Zero storage entered | **-$2.39** <br>*(Storage tier optimized and size reduced).* |
| **Total Monthly Cost** | **$101.67 / month** | **$65.13 / month** | **-$36.54 / month** <br>**(36% Total Savings)** |

---

### My Summary & Takeaways

* **Compute Optimization:** Shifting from a 24/7 `t3.medium` to a scheduled `t3.small` (running only 12 hours a day, 5 days a week) brought our compute costs down drastically. However, the fixed **$44.10** cost for the 500 GB internet data transfer applies to both scenarios, which acts as a price floor for EC2.
* **Storage Optimization:** Downsizing the RDS database storage from an oversized 100 GB to a practical 20 GB shaved off nearly $10 without impacting database performance (`db.t3.micro` remains unchanged).
* **Final Verdict:** Estimate 1 is required if we are launching a live, public-facing **Production** application that users need to access around the clock. Estimate 2 is the ideal setup for our **Development/Testing** environment, allowing us to stop paying AWS during idle nights and weekends.


- **What service is the most expensive in Scenario 1?**

  * Amazon EC2 is by far the most expensive service in Scenario 1, costing $75.37/month out of the $101.67 total. Inside this cost, the most expensive sub-component is the 500 GB Outbound Data Transfer to the Internet, which accounts for $44.10 of that EC2 total.
- **How much money did you save in Scenario 2? What percentage savings?**
  * Total Money Saved: $36.54/month (reducing the bill from $101.67 down to $65.13).
  * Percentage Savings: This represents a 36% total savings on  monthly infrastructure bill.

- **What are the trade-offs of running the EC2 instance only during business hours?**
  * Downtime: The application is completely offline during nights and weekends. If a user tries to access it outside of Monday–Friday, 12 hours/day, it will throw an error.
  * Automation Overhead: AWS does not do this automatically based on a checkbox. You have to write or configure an automation script (like AWS Instance Scheduler using Lambda or Systems Manager) to turn the instance on and off, adding minor operational complexity.
  * Loss of Background Tasks: Any asynchronous tasks, reports, backups, or cron jobs that typically run overnight cannot happen because the machine is powered off.

- **If your website has unpredictable traffic, which pricing model would you use and why?**
  * I should use the On-Demand pricing model combined with an Auto Scaling Group (ASG). Unpredictable traffic means you cannot commit to a fixed amount of resources without risking either wasting money (over-provisioning) or crashing your site (under-provisioning).

- **How would you further optimize costs without impacting performance?**
  * Switch RDS Storage from gp2 to gp3: In my current estimates, my RDS database uses gp2 storage. If I modify it to use gp3, AWS immediately gives me a 7% to 11% cost reduction on storage, while providing the exact same (or better) baseline performance and IOPS.
  * Purchase a 1-Year Schedule-Based Savings Plan