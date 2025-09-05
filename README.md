# Hotel Booking Cancellation – Data Preprocessing Pipeline  

## 📌 Project Overview  
Last-minute booking cancellations create a significant challenge for hotels, leading to revenue loss and inefficient resource allocation.  
The goal of this project is not to build the final prediction model, but to design a **robust data preprocessing pipeline** that transforms the raw dataset (`hotel_bookings.csv`) into a clean, machine-learning-ready format.  

---

## 🔍 Phase 1: Exploratory Data Analysis (EDA) & Data Quality Report  
- Explored dataset with `.info()` and `.describe()` to understand structure and distributions.  
- Visualized **missing values** using heatmaps.  
- Identified **outliers** in numerical columns (`adr`, `lead_time`) via boxplots and IQR.  
- Main data quality issues detected:  
  - Missing values in `company`, `agent`, `children`, `country`.  
  - Outliers in `adr` and `lead_time`.  
  - Duplicate rows present.  

---

## 🛠️ Phase 2: Data Cleaning  
- **Handel Missing Values**: Develop and justify a strategy for each column.   
- **Duplicates**: dropped all exact duplicate rows.  
- **Outliers**: capped extreme values in `adr` (values above 1000 set to 1000).   

---

## ✨ Phase 3: Feature Engineering & Preprocessing  
- **New Features**  
  - `total_guests = adults + children + babies`  
  - `total_nights = stays_in_weekend_nights + stays_in_week_nights`  
  - `is_family`: binary flag for bookings that include children or babies.  
- **Encoding Categorical Variables**  
  - One-Hot Encoding for low-cardinality features (`meal`, `market_segment`, etc.).  
  - Frequency encoding for high-cardinality features such as `country`.  
- **Data Leakage Prevention**  
  - Removed `reservation_status` and `reservation_status_date` since they contain future information.  

---

## ✅ Final Output  
A **cleaned and feature-engineered dataset** ready for machine learning models to predict hotel booking cancellations.  

