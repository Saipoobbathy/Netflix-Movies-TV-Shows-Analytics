# 🎬 Netflix Movies & TV Shows Analytics Dashboard

## 📌 Project Overview

This project analyzes a Netflix Movies and TV Shows dataset using **Microsoft Excel and Power BI** to understand Netflix's content library, identify content trends, and generate meaningful business insights through interactive data visualization.

The project focuses on analyzing movies and TV shows based on content type, release year, country, rating, genre, duration, and date added to Netflix.

---

## 🎯 Project Objectives

The main objectives of this project are:

* Analyze the distribution of Movies and TV Shows on Netflix
* Identify the growth of Netflix content over the years
* Analyze content based on ratings
* Identify countries producing the most Netflix content
* Analyze popular genres and categories
* Identify the most common movie durations
* Analyze the number of titles added to Netflix over time
* Compare Movies and TV Shows
* Create an interactive dashboard for better understanding of Netflix's content library

---

## 📊 Dataset

The dataset contains **8,807 Netflix Movies and TV Shows records** with **12 features**.

### Dataset Columns

| Column         | Description                                    |
| -------------- | ---------------------------------------------- |
| `show_id`      | Unique identifier for each Netflix title       |
| `type`         | Type of content — Movie or TV Show             |
| `title`        | Name of the movie or TV show                   |
| `director`     | Director of the title                          |
| `cast`         | Main cast members                              |
| `country`      | Country or countries associated with the title |
| `date_added`   | Date when the title was added to Netflix       |
| `release_year` | Original release year                          |
| `rating`       | Content rating such as TV-MA, PG-13, etc.      |
| `duration`     | Movie duration or number of TV Show seasons    |
| `listed_in`    | Genre/category of the title                    |
| `description`  | Short description of the title                 |

---

## 🛠️ Tools & Technologies

* **Microsoft Excel** – Data inspection and initial data preparation
* **Power Query** – Data cleaning and transformation
* **Microsoft Power BI** – Data visualization and dashboard development
* **DAX** – Calculated measures and KPIs

---

## 🔄 Project Workflow

```text
Netflix Dataset
      ↓
Data Cleaning & Transformation
      ↓
Microsoft Excel / Power Query
      ↓
Data Analysis
      ↓
Power BI Data Modeling
      ↓
DAX Measures & KPIs
      ↓
Interactive Dashboard
      ↓
Business Insights
```

---

## 🧹 Data Preparation

The dataset was prepared before creating the Power BI dashboard.

The following steps were performed:

* Checked for duplicate records
* Identified missing values
* Cleaned and standardized data
* Converted `date_added` into a usable date format
* Separated and analyzed content categories
* Prepared genre and country information for analysis
* Checked data types
* Prepared calculated fields required for dashboard analysis

---

## 📈 Key KPIs

The dashboard provides important KPIs such as:

* **Total Titles**
* **Total Movies**
* **Total TV Shows**
* **Number of Countries**
* **Number of Genres**
* **Average Release Year**
* **Content Added Over Time**

---

## 📊 Dashboard Analysis

The Power BI dashboard provides analysis of:

### 🎥 Content Type Analysis

* Movies vs TV Shows
* Percentage distribution of Movies and TV Shows

### 🌍 Country Analysis

* Countries with the highest number of Netflix titles
* Geographic distribution of Netflix content

### 🎭 Genre Analysis

* Most common genres
* Genre distribution across Netflix content

### ⭐ Rating Analysis

* Most common content ratings
* Comparison of ratings across Movies and TV Shows

### 📅 Time Analysis

* Content added to Netflix by year
* Release-year trends
* Growth of Netflix's content library

### ⏱️ Duration Analysis

* Distribution of movie durations
* TV Show season distribution

---

## 💡 Key Business Insights

The analysis helps identify:

* Whether Netflix's library is dominated by Movies or TV Shows
* The countries contributing the most content
* The most popular genres available on Netflix
* The most common audience ratings
* How Netflix's content library has changed over time
* Trends in movie duration and TV Show seasons
* Changes in content additions across different years

---

## 🖥️ Power BI Dashboard

![Netflix Power BI Dashboard](screenshots/netflix_dashboard.png)

---

## 📂 Project Structure

```text
Netflix-Movies-TV-Shows-Analytics/
│
├── data/
│   └── netflix_dataset.csv
│
├── powerbi/
│   └── netflix_dashboard.pbix
│
├── screenshots/
│   └── netflix_dashboard.png
│
└── README.md
```

---

## 🚀 Project Outcome

This project demonstrates the complete workflow of a beginner-to-intermediate **Data Analytics project using Excel and Power BI**.

It covers:

* Data cleaning
* Data transformation
* Exploratory analysis
* KPI development
* Data visualization
* Dashboard development
* Business insight generation

The final interactive Power BI dashboard provides a clear view of Netflix's content library and helps users explore trends across content type, genre, country, rating, release year, and other attributes.

---

## 👤 Author

**Sai Poobbathy**

**Skills Demonstrated:**
Microsoft Excel | Power Query | Power BI | DAX | Data Cleaning | Data Visualization | Business Analytics
