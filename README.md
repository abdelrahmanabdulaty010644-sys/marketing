# 📊 Marketing Campaigns Analytics: From Raw Data to Strategic Decisions

## 🎯 Project Philosophy
> **"Analytics isn't about generating numbers… Analytics is about transforming data into actionable decisions."**

In this project, I analyzed a major marketing campaign with a total spend of **$40 Million** targeting **8,000 customers**. Instead of jumping straight to the final results, I broke down the problem into core strategic questions, leveraging the joint power of **SQL** for robust data processing and **Power BI** for building impactful visual insights.

---

## 🚀 The Analytics Journey (Workflow Stages)

### 1️⃣ Was the Campaign Financially Successful? (Extracting Raw Truths)
Using **SQL**, I calculated the core financial metrics to evaluate overall campaign performance:
* **Cost per Conversion:** Stood at `5,705`
* **Conversion Rate:** Achieved an outstanding `87.65%`

**SQL Techniques Applied:**
* `SUM(TotalSpend)` to calculate the total overall expenditure.
* `COUNT(CustomerID)` to determine the size of the target customer base.
* `Conditional Aggregation` & `GROUP BY` to prepare and structure the metrics.

---

### 2️⃣ Which Channel Performed the Best? (Identifying Efficiency)
By leveraging smart aggregation via `GROUP BY Channel`, I evaluated each channel's performance (Total Conversions, Total Spend, Cost per Conversion). The findings revealed:
* **SEO:** The most efficient channel with the lowest acquisition cost.
* **Referral:** Highest in absolute conversion volume, but at a significantly higher cost.
* **The Takeaway:** The performance gap between the top 3 channels was subtle, meaning the decision required a deeper visual perspective.

---

### 3️⃣ Transitioning to Power BI (Turning Cold Tables into Visual Patterns)
This is where **Microsoft Power BI** came into play, transforming silent tabular data into an **Interactive Dashboard** that decision-makers can read and comprehend in seconds.

**Key Dashboards Components & Visuals:**
* Dynamic performance comparison across marketing channels.
* Age distribution and income analysis vs. conversion rates.
* **Scatter Plot (Income vs. Conversion Rate):** Instantly revealed that while the highest-income segment has a higher conversion rate, the largest volume and most profitable segment for the campaign actually came from the middle-income class (an insight that would have been completely lost in a standard data table).

---

### 4️⃣ Customer Behavior Breakdown
I segmented user engagement time (`TimeOnSite`) into distinct categories via SQL, then utilized Power BI to implement:
* **Funnel Visualization** to monitor the customer journey.
* **Dynamic Filtering** to track behavior by age or acquisition channel.
* **Strategic Discovery:** Found that the highest purchase rate occurs when a user spends **10–15 minutes** on the site. This proves that engagement isn't just a vanity metric—it's a tangible indicator of purchase intent.

---

### 5️⃣ New vs. Returning Customers (Acquisition vs. Retention)
I separated customer segments both numerically and visually to monitor the campaign's structural balance:
* **New Customers:** 838 users targeted, 648 converted (Strong success in Acquisition).
* **Returning Customers:** Generated 6,364 purchases (Excellent success in Retention).
* **The Takeaway:** The campaign succeeded in both goals, achieving a healthy equilibrium.

---

## 📊 Dashboard Visuals

> 💡 **Tip:** Upload your dashboard screenshots into your GitHub repository and replace the placeholder URLs below with your actual image paths to display them live.

### 🖼️ Marketing Performance Overview
![Marketing Dashboard Screen 1](https://github.com/abdelrahmanabdulaty010644-sys/Social-Media-Performance-Dashbord/blob/main/Screenshot%202026-06-18%20161311.png)

### 🖼️ Customer Behavior & Funnel Analysis
![Marketing Dashboard Screen 2](https://github.com/abdelrahmanabdulaty010644-sys/phone_Analysis/blob/main/Screenshot%202026-06-18%20153614.png)

---

## 💡 Conclusion

* **SQL:** Helped me understand the data, answering the question: *(What happened?)*.
* **Power BI:** Allowed me to explain it, answering the question: *(Why did it happen?)*.

Data analytics is not just about tools; it is a **mindset** that selects the right tool at the right stage to guide businesses toward confident, data-backed growth.

---

## 🛠️ Tools & Tech Stack
* **SQL (PostgreSQL / SQL Server)** - Data extraction, complex aggregations, and customer segmentation.
* **Microsoft Power BI** - Data modeling, data cleaning (Power Query), and interactive dashboard design.
* **Microsoft Excel** - Initial data auditing and quick staging.

---
📩 **Let's Connect! Feel free to reach out to discuss the project further:**
* [LinkedIn](https://www.linkedin.com/in/abdelrahman-mohamed-1034b7387/)
* [Email](mailto:abdelrahman.abdulaty@gmail.com)
