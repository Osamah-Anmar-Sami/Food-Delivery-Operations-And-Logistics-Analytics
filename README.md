# Food-Delivery-Operations-And-Logistics-Analytics

An interactive **Looker Studio** dashboard analyzing **50,000 food delivery orders** to uncover customer demand patterns, restaurant preparation bottlenecks, and last-mile delivery performance.

🔗 **[Download The Dataset](https://www.kaggle.com/datasets/dharmendrapandit12/food-delivery-time-prediction-dataset)** |🔗 **[View Live Interactive Dashboard](https://datastudio.google.com/s/rHCiztSoOlw)** | 📄 **[Download Full PDF Report](./End-to-End_Food_Delivery_Operations_&_Performance_Report.pdf)**

---

## 📊 Executive Summary & Key Insights

### 1. Order Volume & Demand Patterns
* **Scale & Split:** Analyzed **50,000 total orders**, consisting of **35,820 weekday orders** (71.6%) and **14,180 weekend orders** (28.4%), alongside **2,455 festival orders**.
* **Peak Ordering Hours:** Demand spikes sharply during dinner (**19:00** with 4,773 orders; **18:00–20:00** accounting for 12,424 orders) and lunch (**12:00–13:00** with 7,334 orders).
* **Top Cuisines:** **North Indian** (9.5K) and **Biryani** (7.8K) lead order volume, followed by Pizza (6.7K) and Chinese (6.1K).

### 2. Restaurant & Kitchen Preparation Performance
* **Operational Baseline:** Average preparation time is **24 minutes** across **3 items per order**, maintaining a **4.18/5.0** average restaurant rating.
* **Cuisine Bottlenecks:** **Biryani** (34 min) and **North Indian** (30 min) require more than double the prep time of **Desserts** and **Bakery** items (13 min each).
* **Kitchen Load Impact:** High restaurant load increases average preparation time to **27 minutes**, compared to **22 minutes** during low-load periods.

### 3. Last-Mile Logistics & Fleet Performance
* **Delivery Metrics:** Average delivery time is **84 minutes** across **1.31M+ total km** traveled, at an average speed of **31.76 km/h** and a **3.95/5.0** rider rating.
* **External & Fleet Factors:**
  * **Traffic & Weather:** Severe traffic pushes delivery times to **134 minutes** (vs. 76 min in low traffic), while storms increase average delivery time to **114 minutes** (vs. 77 min in clear weather).
  * **Vehicle Efficiency:** Standard **bikes** are the fastest fleet option (**72 min** avg), whereas **bicycles** average **130 minutes**.

---

## 🖼️ Dashboard Preview

### Page 1: Order Volume And Demand Patterns
![Order Volume and Demand Patterns](./images/01_Order_Volume_And_Demand_Patterns.jpg)

### Page 2: Restaurant And Preparation Performance
![Restaurant and Preparation Performance](./images/02_Restaurant_And_Preparation_Performance.jpg)

### Page 3: Last-Mile Logistics And Fleet Performance
![Last-Mile Logistics and Fleet Performance](./images/03_Last_Mile_Logistics_And_Fleet_Performance.jpg)

---

## 🛠️ Tools & Skills Applied
* **BI & Visualization:** Google Looker Studio (Scorecards, Time Series, Bar Charts, Paginated Tables, Custom KPIs)
* **Analytics Focus:** Demand Forecasting, SLA & Bottleneck Analysis, Fleet & Logistics Optimization

---
