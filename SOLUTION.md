# Lab Solution: Cloud Cost Estimation and Budgets

**Student Name:** Hafiz Abdul Quddus
**Date:** 14-07-20256
**Lab Completion Time:** 90 minutes

## Step 1 Create a Cost Estimate

**Scenario:** You're deploying a simple web application with the following requirements:

- **Web Server:** 1 EC2 t3.medium instance running 24/7
- **Database:** 1 RDS db.t3.micro instance (MySQL)
- **Storage:** 100 GB in S3 Standard
- **Data Transfer:** 500 GB outbound per month
- **Region:** US East (N. Virginia)

**Using AWS Pricing Calculator:**

1. Navigate to [https://calculator.aws](https://calculator.aws/)
2. Click "Create estimate"
3. **Add EC2 Instance:**

   - Search for "EC2"
   - Click "Configure"
   - **Region:** US East (N. Virginia)
   - **Instance type:** t3.medium
   - **Pricing strategy:** On-Demand
   - **Number of instances:** 1
   - **Usage:** 730 hours/month (24/7)
   - **Operating system:** Linux
   - Add to estimate
4. **Add RDS Database:**

   - Search for "RDS"
   - **Database engine:** MySQL
   - **Instance type:** db.t3.micro
   - **Deployment:** Single-AZ
   - **Storage:** 20 GB General Purpose SSD
   - **Usage:** 730 hours/month
   - Add to estimate
5. **Add S3 Storage:**

   - Search for "S3"
   - **Storage class:** S3 Standard
   - **Storage amount:** 100 GB per month
   - **PUT requests:** 10,000 per month
   - **GET requests:** 100,000 per month
   - Add to estimate
6. **Add Data Transfer:**

   - In EC2 configuration, scroll to "Data Transfer"
   - **Outbound data transfer:** 500 GB per month
   - Update estimate
7. **Review Total:**

   - See monthly and 12-month total costs
   - Identify which service costs the most
8. **Save and Share:**

   - Click "Save estimate"
   - Click "Share" → "Generate public link"
   - Copy the link

**Expected outcome:** Total monthly cost estimate around $70-90/month.

**Deliverable: AWS Pricing Calculator Links**

- Scenario 1 (baseline) public link: [calculator.aws/#/estimate?utm_source=chatgpt.com&amp;id=11b3830da18a5795b0975eda01b9bec28546cf41](https://calculator.aws/#/estimate?utm_source=chatgpt.com&id=11b3830da18a5795b0975eda01b9bec28546cf41)

**Screenshot 1: Baseline Cost Estimation**
![base estimate](screenshots/01-base-estimate.png) 

---

### Step 2: Compare Cost Scenarios

Now create a second estimate with cost optimizations:

**Scenario 2 (Optimized):**

- **Web Server:** 1 EC2 t3.small (instead of medium) running only business hours (12 hours/day, 5 days/week)
- **Database:** Same as before
- **Storage:** 100 GB in S3 Intelligent-Tiering (instead of Standard)
- **Data Transfer:** Same as before

1. Create a new estimate in the calculator
2. Configure the optimized scenario
3. Compare the two estimates:

   - What's the cost difference?
   - What are the trade-offs?
   - When would each scenario be appropriate?
4. Save this estimate as well

<pre class="vditor-reset" placeholder="" contenteditable="true" spellcheck="false"><hr data-block="0" class=""/></pre>

**Deliverable: AWS Pricing Calculator Links**

**Document your findings in a text file:** `cost-analysis.txt`

- Scenario 2 (optimized) public link: [calculator.aws/#/estimate?utm_source=chatgpt.com&amp;id=da9e50b576d8b4381a5604939e3320accd2e89ab](https://calculator.aws/#/estimate?utm_source=chatgpt.com&id=da9e50b576d8b4381a5604939e3320accd2e89ab)

**Screenshot 2: Optimized Cost Estimation**
![optimized estimate](screenshots/02-optimized-estimate.png)

---

### Step 3: Set Up a Billing Alarm

**Enable Billing Alerts:**

1. Sign in to AWS Console (use root user or IAM user with billing permissions)
2. Navigate to: Click your account name (top right) → Billing Dashboard
3. Left sidebar → "Billing preferences"
4. Check ☑ "Receive Billing Alerts"
5. Enter your email address
6. Click "Save preferences"

**Create CloudWatch Billing Alarm:**

1. Navigate to CloudWatch:

   - AWS Console → Search "CloudWatch" → CloudWatch Dashboard
2. Left sidebar → Alarms → Billing
3. Click "Create alarm"
4. Click "Select metric"
5. Choose: Billing → Total Estimated Charge
6. Check ☑ USD
7. Click "Select metric"
8. **Set threshold:**

   - **Whenever EstimatedCharges is:** Greater than
   - **Threshold value:** `10` (USD)
9. Click "Next"
10. **Configure notification:**

    - **Alarm state trigger:** In alarm
    - **SNS topic:** Create new topic
    - **Topic name:** `billing-alerts`
    - **Email:** Your email address
    - Click "Create topic"
11. Click "Next"
12. **Name the alarm:**

    - **Alarm name:** `billing-alert-$10`
    - **Description:** `Alert when estimated charges exceed $10`
13. Click "Next"
14. Review and click "Create alarm"
15. **Confirm SNS subscription:**

    - Check your email
    - Click the confirmation link

**Expected outcome:** You'll receive an email if your estimated monthly bill exceeds $10.

**Take a screenshot** of your alarm configuration.

**Deliverables:**

**Screenshot 3: Alaram Configuration**

![optimized estimate](screenshots/03-Alarm-Configuration.png)

**Screenshot 4: Alarm Notification**

![optimized estimate](screenshots/04-Alarm-notification.png)

---

### Step 4: Enable and Explore Cost Explorer

**Enable Cost Explorer:**

1. Billing Dashboard → Cost Explorer
2. If not enabled, click "Enable Cost Explorer"

   - Note: May take up to 24 hours to populate data
3. If already enabled, click "Launch Cost Explorer"

**Explore Your Costs:**

1. **Monthly costs:**

   - View last 3 months of spending
   - Identify trends
2. **Cost by service:**

   - Group by: Service
   - See which services cost the most
3. **Daily costs:**

   - Change granularity to "Daily"
   - Identify any spikes
4. **Forecast:**

   - Enable "Forecast"
   - See predicted costs for next month

**Take screenshots** of:

- Cost by service (pie chart or bar chart)
- Daily cost trend
- Forecasted costs

**Screenshot 5: Cost by Service**

![optimized estimate](screenshots/05-cost-by-service.png)

**Screenshot 6: Daily cost trends**

![optimized estimate](screenshots/06-daily-trends.png)

**Screenshot 7: Forecasted cost**

![optimized estimate](screenshots/07-forcasted-cost.png)

---

### Step 5: Analyze and Document

Create a document `SOLUTION.md` with:

**1. Cost Estimates:**

- Link to Scenario 1 (baseline) estimate: [calculator.aws/#/estimate?utm_source=chatgpt.com&amp;id=11b3830da18a5795b0975eda01b9bec28546cf41](https://calculator.aws/#/estimate?utm_source=chatgpt.com&id=11b3830da18a5795b0975eda01b9bec28546cf41)
- Link to Scenario 2 (optimized) estimate: [calculator.aws/#/estimate?utm_source=chatgpt.com&amp;id=da9e50b576d8b4381a5604939e3320accd2e89ab](https://calculator.aws/#/estimate?utm_source=chatgpt.com&id=da9e50b576d8b4381a5604939e3320accd2e89ab)
- Comparison table showing cost differences (given below)

**2. Cost Comparison Table**

| Item               |                   Scenario 1: Baseline | Scenario 2: Optimized |
| ------------------ | -------------------------------------: | --------------------: |
| Monthly cost       |                   **$87.62**  $ |                $64.86 |
| Annual cost        | **$1,051.44**  |              $ |               $778.32 |
| Monthly savings    |                                        |      **$22.76** |
| Annual savings     |                                        |     **$273.12** |
| Percentage savings |                                        |      **25.97%** |

**3.Screenshots**

**Screenshot 8: Pricing Calculator estimate (both scenarios)**

![optimized estimate](screenshots/08-compare-cost-estimation.png)

**Screenshot 9: Billing alarm configuration**

![optimized estimate](screenshots/03-Alarm-Configuration.png)

**Screenshot 10: Cost Explorer views**

![optimized estimate](screenshots/05-cost-by-service.png)

**4. Analysis Part** :
Answer these questions:

- **What service is the most expensive in Scenario 1?**

  **Amazon RDS for MySQL** is the most expensive service:

  Monthly:**$54.86**

  Annual:**$658.32**

  About**62.6%** of the total baseline cost
- **How much money did you save in Scenario 2? What percentage savings?**

  I saved:

**
    $22.76 per month**

**
    $273.12 per year**

**
    25.97%** , approximately **26%**

    The main saving came from changing EC2 from a**t3.medium running 730 hours per month** to a  **t3.small running 12 hours per day** .

- **What are the trade-offs of running the EC2 instance only during business hours?**

  The main benefit is lower cost. However, the website becomes unavailable when the EC2 instance is stopped. Visitors outside business hours cannot access it. This approach is more 	appropriate for development, testing, internal systems, or demonstration websites—not a normal public WordPress website.
- **If your website has unpredictable traffic, which pricing model would you use and why?**

  On-Demand pricing has no long-term commitment and is suitable for irregular workloads that cannot be interrupted. Auto Scaling can automatically add or remove instances as traffic changes.
- **How would you further optimize costs without impacting performance?**

  RDS is the largest expense, so monitor CPU, memory, connections, and storage before selecting a smaller database or another suitable option. Such as caching, Auto Scaling, Reviewing S3 configuration:

## Verification Checklist

- [X] Two cost estimates created and saved
- [X] Billing alarm configured for $10 threshold
- [X] SNS subscription confirmed (check email)
- [X] Cost Explorer enabled and explored
- [X] All required screenshots taken
- [X] Analysis questions answered thoroughly
- [X] Links and files submitted

## Learning Reflection

**1. What surprised you most about AWS pricing?**

AWS pricing is flexible, but small charges from EC2 insstances, storage, data transfer, and unused resources can quickly add up.

**2. How would you explain "pay-as-you-go" to a non-technical person?**

It is like paying an electricity bill: you pay only for the computing resources you use instead of buying the entire system upfront. EC2 On-Demand pricing charges for running capacity without a long-term commitment.

**3. What strategies would you use to prevent a surprise $1,000 bill?**

Set AWS Budgets and billing alerts, enable Cost Anomaly Detection, regularly check Cost Explorer, stop unused instances, delete unnecessary storage, restrict resource creation with IAM, and avoid leaving expensive services running.

**4. How does cloud pricing compare to buying your own servers?**

Cloud computing has lower upfront costs, flexible scaling, and payment based on usage. Buying servers requires a large initial investment, maintenance, electricity, cooling, and replacement costs, but it may be cheaper for stable, long-term workloads with consistently high usage.

|  |  |  |
| - | - | - |
