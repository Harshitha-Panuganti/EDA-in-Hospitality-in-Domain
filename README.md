# 🏨 AtliQ Hotels Data Analysis | Python EDA Project

## 📌 Problem Statement

AtliQ Grands, a luxury & business hotel chain operating across Delhi, Mumbai, Hyderabad, and Bangalore, was losing market share and revenue to competitors.

To tackle this challenge, the management decided to leverage data analytics for better decision-making.

As a Data Analyst, the objective of this project was to analyze the hotel booking data warehouse and uncover actionable business insights that could improve occupancy, revenue, customer satisfaction, and overall business performance.

---

## 🖼️ Project Snapshot

<img width="536" height="247" alt="image" src="https://github.com/user-attachments/assets/e916b6b2-aa0b-44ba-be96-1e03421bc0f0" />

---

## 🛠️ Tools & Technologies

- Python
  - Pandas
  - Matplotlib
- Jupyter Notebook
- Star Schema Data Modeling

---

## 🧹 Data Cleaning & Preprocessing

- Removed invalid records with negative guest counts
- Applied 3-sigma outlier detection on revenue columns
- Fixed inconsistent date formats using `pd.to_datetime()`
- Handled 77,899 missing ratings *(expected because not all guests provide reviews)*

---

## 📊 Key Insights

### 1️⃣ Occupancy Analysis

- Weekend occupancy: **72.39%**
- Weekday occupancy: **50.90%**
- Presidential rooms had the highest occupancy at **59.30%**
- Delhi recorded the highest occupancy at approximately **62%**

### 2️⃣ Revenue Analysis

- Mumbai generated the highest revenue: **₹66.8 Cr**
- May was the strongest month: **₹6.09 Cr**
- June was the weakest month: **₹5.29 Cr**

### 3️⃣ Property Performance

- 🏆 Top Performer: **AtliQ Exotica — ₹3.24 Cr**
- 📉 Lowest Performer: **AtliQ Seasons — ₹66.7 L**

### 4️⃣ Customer Ratings

- ⭐ Highest rated city: **Delhi (3.79)**
- ⚠️ Lowest rated city: **Bangalore (3.41)**

### 5️⃣ Booking Platform Analysis

- "Others" category generated the highest revenue, indicating heavy OTA dependency
- Direct booking channels are underutilized, leading to commission leakage risks

---

## 💡 Business Recommendations

- Launch weekday discount campaigns to improve occupancy
- Improve service quality in Bangalore properties
- Promote direct booking channels to reduce OTA commissions
- Re-evaluate the strategy for AtliQ Seasons due to low performance

---

## 📁 Project Structure

```bash
├── fact_bookings.csv
├── fact_aggregated_bookings.csv
├── dim_hotels.csv
├── dim_rooms.csv
├── dim_date.csv
├── new_data_august.csv
├── AtliQ_Hotels_EDA.ipynb
└── README.md
```

---

## 🚀 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning & Transformation
- Business Insight Generation
- Data Visualization
- Revenue Analysis
- Customer Behavior Analysis
