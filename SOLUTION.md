# AWS Cost Estimation Lab Solution

## 🔗 Estimates

- Scenario 1 (Baseline):  
  https://calculator.aws/#/estimate?id=a92bd7f8c5cc900917d55f3f39daa0e839f3ce62  

- Scenario 2 (Optimized):  
  https://calculator.aws/#/estimate?id=e7db015854daac80a93e3107783bd1a67ab0a263  

---

## 📊 Cost Comparison

| Aspect            | Scenario 1 (t3.medium, 24/7) | Scenario 2 (t3.small, business hours) |
|------------------|-----------------------------|--------------------------------------|
| **EC2 Cost**      | $30.37                      | $5.41                                |
| **RDS Cost**      | $54.86                      | $54.86                               |
| **S3 Cost**       | $2.35 (Standard)            | $2.32 (Intelligent-Tiering)          |
| **Data Transfer** | $45.00                      | $45.00                               |
| **Total Cost**    | **$132.58/month**           | **$107.59/month**                    |
| **Availability**  | 24/7 uptime                 | Business hours only (~260h/month)    |
| **Performance**   | Higher (t3.medium)          | Lower (t3.small)                     |
| **Scalability**   | Better for higher traffic   | Limited capacity                     |
| **Reliability**   | Always running              | Depends on scheduling                |
| **Operations**    | Simple                      | Requires start/stop automation       |
| **Storage Type**  | S3 Standard                 | S3 Intelligent-Tiering               |

---

## 🖼️ Screenshots

### AWS Pricing Calculator
![Amazon Calculator](screenshots/01-amazon-calculator.png)

### Cost Comparison
![Compare Cost Scenarios](screenshots/02-amazon-calculator.png)

### Data Transfer
![Data Transfer](screenshots/03-datatransfer.png)

### Billing Alarm
![Alarm Configuration](screenshots/04-alarm-configuration.png)

### Cost Explorer
![Explore Cost Explorer](screenshots/05-explore-cost-explorer.png)

---

## Analysis

### 1. Most expensive service (Scenario 1)
The most expensive service is Amazon RDS ($54.86/month).  
It costs more than both EC2 and data transfer.

### 2. Savings in Scenario 2
Scenario 1 costs $132.58 and Scenario 2 costs $107.59.  
This means a saving of $24.99 which is about 18.9 percent.

### 3. Trade-offs (business hours EC2)
The application is not available all the time and only runs during business hours.  
Performance is lower and it requires automation to start and stop the instance.

### 4. Best pricing model for unpredictable traffic
On Demand is the best option because it adapts to changes without commitment.  
It avoids paying for unused capacity during low traffic periods.

### 5. Further cost optimization
Auto Scaling helps match resources with demand and avoid overprovisioning.  
Using caching and optimizing the database can reduce costs without affecting performance.

---

## Learning Reflection

### What surprised you most about AWS pricing?
I was surprised that data transfer and databases can cost more than the server itself.  
It showed me that small components can have a big impact on the final bill.

### How would you explain pay as you go to a non technical person?
You only pay for what you use like electricity or water at home.  
If you use less you pay less and if you use more the cost increases.

### What strategies would you use to prevent a surprise $1,000 bill?
I would set budget alerts to get notified when costs increase.  
I would also regularly check usage and turn off unused resources.

### How does cloud pricing compare to buying your own servers?
Cloud is more flexible because there is no large upfront cost.  
Owning servers can be cheaper long term but requires a big initial investment.