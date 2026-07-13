# Lab Solution

Name: Julio Cesar Aldana Almanza

GitHub Username: Jcaldana97

---

# Part 1: Create a Cost Estimate

Estimation link: https://calculator.aws/#/estimate?id=3925cb92cff03c3f2ec216fd1031dcd5ad5374cd
Most expensive service: RDS for MySQL
Cost estimate (Monthly): 87.62 USD

### Screenshots

![Cost Estimation](screenshots/01-pricing-calculator.png)

---

# Part 2: Compare Cost Scenarios

Estimation link: https://calculator.aws/#/estimate?id=5ff6456778b9de4006761ebd573175d5298ffa88
New Cost (Monthly): 73.45 USD

### Screenshots

![Cost Optimization](screenshots/02-cost-optimization.png)

### Cost differences:

| Service | Difference | Original Price | Optimized Price |
|----------|----------|------------------|------------------|
| EC2 |  EC2 t3.small (instead of medium) running only business hours | 30.37 | 16.27 |
| RDS | NA | 54.86 | 54.86 |
| S3 | 100 GB in S3 Intelligent-Tiering (instead of Standard) | 2.39 | 2.32 |

---

# Part 3: Setting up a billing alarm

### Screenshots

![Billing Alarm](screenshots/03-billing-alarm-config.png)

---

# Part 4: Enable and Explore Cost Explorer

### Screenshots
![Cost Explorer](screenshots/04-cost-explorer-by-service.png)
![Daily Cost Trend](screenshots/04-daily-cost-trend.png)


## Reflection Questions

### 1. What service is the most expensive in Scenario 1?

```
RDS for MySQL
__________________________________________________________
```

### 2. How much money did you save in Scenario 2? What percentage savings?

```
14.17 per month (Saving 16%)
_____________________________________________________________
```

### 3. What are the trade-offs of running the EC2 instance only during business hours?

```
Less powerfull server, limitation by backup
When would each scenario be appropiate? 
Depending on the amount of data and the frequency it is used. 
The optimated scenario is perfect for servers that require to be working during workdays.
_____________________________________________________________
```

### 4. If your website has unpredictable traffic, which pricing model would you use and why?

```
On-demand, since we don't know when we will use the server and needs to be ready to handle the data.
_____________________________________________________________
```

### 5. How would you further optimize costs without impacting performance?

```
Optimize Storage or type of backup
_____________________________________________________________
```