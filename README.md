#  Food Delivery Operations Analytics Dashboard

##  Project Overview

The food delivery industry operates in a highly dynamic environment where factors such as traffic congestion, weather conditions, delivery distance, and operational constraints directly influence delivery performance and customer satisfaction.

This project presents an end-to-end data analytics solution that analyzes food delivery operations data to uncover key business insights, identify operational bottlenecks, and support data-driven decision-making through an interactive Power BI dashboard.

The project covers the complete analytics workflow, including data cleaning, feature engineering, exploratory data analysis (EDA), and dashboard development.

---

##  Business Problem

Food delivery companies need to ensure timely deliveries while maintaining high customer satisfaction. However, multiple factors such as:

- Road traffic density
- Weather conditions
- Delivery distance
- Festivals and demand spikes
- Multiple deliveries assigned to riders

can significantly impact delivery performance.

The objective of this project is to analyze these factors and provide actionable insights to optimize delivery operations.

---

##  Project Objectives

- Analyze delivery performance and operational efficiency.
- Identify factors contributing to delivery delays.
- Study customer demand patterns and peak ordering hours.
- Evaluate the impact of traffic, weather, festivals, and multiple deliveries.
- Build an interactive dashboard to support business decision-making.

---

## 🛠️ Tech Stack

### Programming & Analysis

- Python
- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn

### Business Intelligence

- Power BI
- DAX

### Development Environment

- Jupyter Notebook

---

## 📂 Dataset Information

- **Source:** Kaggle
- **Total Records:** 45,593
- **Features:** 20+

### Key Features

| Feature | Description |
|----------|-------------|
| Delivery_person_Age | Age of delivery partner |
| Delivery_person_Ratings | Delivery partner rating |
| Weatherconditions | Weather during delivery |
| Road_traffic_density | Traffic density |
| Type_of_vehicle | Delivery vehicle used |
| Festival | Festival indicator |
| City | City type |
| Time_taken(min) | Delivery completion time |
| Delivery Coordinates | Restaurant and customer location coordinates |

---

## 🔄 Project Workflow

```text
Data Collection
        ↓
Data Cleaning
        ↓
Feature Engineering
        ↓
Exploratory Data Analysis
        ↓
Business Insights Generation
        ↓
Power BI Dashboard Development

```
##  Data Cleaning & Preprocessing

Real-world datasets often contain missing values, inconsistent formatting, incorrect data types, and invalid observations. Therefore, extensive data cleaning and preprocessing were performed to ensure high-quality analysis.

### 1. Missing Value Standardization

The dataset contained missing values represented as string literals (`'NaN'`) instead of actual null values.

- Converted all string `'NaN'` values to `np.nan` for proper missing value handling.

```python
df.replace('NaN', np.nan, inplace=True)
```

---

### 2. Removal of Extra Whitespaces

Several categorical columns contained leading and trailing spaces.

- Removed unnecessary whitespaces from all object-type columns to maintain consistency.

```python
for col in df.select_dtypes(include='object').columns:
    df[col] = df[col].str.strip()
```

---

### 3. Data Type Conversion

Many columns were imported with incorrect data types.

The following conversions were performed:

| Column | Original Type | Converted Type |
|---------|--------------|----------------|
| Delivery_person_Age | Object | Numeric |
| Delivery_person_Ratings | Object | Numeric |
| multiple_deliveries | Object | Numeric |
| Order_Date | Object | Datetime |
| Time_Orderd | Object | Datetime |
| Time_Order_picked | Object | Datetime |
| Time_taken(min) | Object | Integer |

---

### 4. Categorical Value Standardization

Several categorical values contained inconsistencies.

#### Weather Conditions

The prefix `"conditions"` was removed from weather categories.

**Example:**

```text
conditions Fog → Fog
conditions Sunny → Sunny
```

#### City Names

Corrected spelling inconsistencies.

```text
Metropolitian → Metropolitan
```

---

### 5. Missing Value Treatment

Missing values were identified and treated using appropriate statistical techniques.

#### Numerical Columns

Missing values in numerical columns were imputed using the **median** to reduce the impact of outliers.

Columns:

- Delivery_person_Age
- Delivery_person_Ratings
- multiple_deliveries

```python
for col in numerical_cols:
    df[col] = df[col].fillna(df[col].median())
```

#### Categorical Columns

Missing values in categorical columns were imputed using the **mode**.

Columns:

- Road_traffic_density
- Festival
- City

```python
for col in categorical_cols:
    df[col] = df[col].fillna(df[col].mode()[0])
```

---

### 6. Invalid Value Treatment

The dataset contained unrealistic values.

#### Delivery Person Age

The following ages were considered invalid:

```text
15 years
50 years
```

These values were replaced with missing values and subsequently imputed.

#### Delivery Ratings

A rating value of:

```text
6.0
```

was identified as invalid because ratings should range between 1 and 5.

The invalid values were replaced with missing values and imputed using the median.

---

### 7. Date and Time Cleaning

Date and time columns were transformed into proper datetime formats.

- Converted order dates into datetime objects.
- Converted order and pickup times into time format.
- Standardized all temporal features for downstream analysis.

---

### 8. Outlier Detection and Treatment

Delivery distances were calculated using the Haversine formula.

During analysis, approximately **431 records (~0.95% of total records)** showed unrealistic delivery distances greater than **50 km**.

These observations were primarily caused by invalid geographic coordinates.

Since food delivery operations are typically local, these records were removed from the dataset.

```python
df = df[df['delivery_distance_km'] <= 50]
```

---

### 9. Final Data Quality Check

After preprocessing:

✅ Missing values were handled.

✅ Duplicate records were verified.

✅ Data types were standardized.

✅ Invalid observations were treated.

✅ Outliers were removed.

This resulted in a clean and analysis-ready dataset suitable for business intelligence and advanced analytics.
