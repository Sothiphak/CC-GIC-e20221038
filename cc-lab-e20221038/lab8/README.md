# Cloud Lab 8 Submission — Cost Estimation

Lab 8: cost estimation of a three-tier web application with AWS Pricing Calculator.

- **Student name:** Sopheap Sothiphak
- **Student ID:** e20221038
- **Date completed:** 26 December 2026
- **Public estimate link:** https://calculator.aws/#/estimate?id=af333d68c60b1254c306c80cb4b6e56320e840e5
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 244.92 | 2,939.04 |
| **Total** | **328.58** | **3,942.96** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

   Amazon RDS for MySQL costs the most: 244.92 USD of the 328.58 USD monthly total. It is a db.m6g.large in Multi-AZ, so I pay for a primary and a standby database, both running all month.
2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

   The RDS cost drops from 244.92 to 122.46 USD per month, which is half. I lose the standby in a second Availability Zone and automatic failover, so a failure of the instance or its zone means longer downtime.
3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

   The second instance runs only at peak (8 h 30 min on weekdays), and I pay On-Demand only for the hours used. The instance cost is 11.86 USD per month, compared with about 24.53 USD for two t4g.small running all the time (2 x 730 h x 0.0168 USD).
4. Why is it useful to estimate the cost of an architecture **before** deploying it?

   It shows which parts cost the most while the design is still easy to change. I can compare options, set a budget and avoid an unexpected monthly bill.

## AI note (optional)

I used Claude (AI) to fill in the calculator, capture screenshots and draft this report. The shared link was reopened to confirm the monthly total of 328.58 USD.
