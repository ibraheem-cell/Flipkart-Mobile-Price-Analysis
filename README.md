# 📱 Flipkart Mobile Price Analysis | Web Scraping & EDA

## 📌 Project Overview

This project focuses on collecting, cleaning, transforming, and analyzing mobile phone data from Flipkart using Python.

The primary objective is to explore mobile phone pricing, brand performance, technical specifications, discounts, and customer engagement through web scraping and Exploratory Data Analysis (EDA).

This project demonstrates an end-to-end data analytics workflow using real-world e-commerce data.

## 🎯 Project Objectives

- Extract mobile phone information from Flipkart using web scraping.
- Convert unstructured website data into a structured dataset.
- Perform data cleaning and transformation using Pandas and Regular Expressions.
- Analyze brand-wise mobile phone pricing.
- Explore the relationship between RAM and price.
- Compare storage and battery capacities.
- Analyze brand-wise discount patterns.
- Generate meaningful insights through data visualization.

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Requests | Retrieving website data |
| BeautifulSoup | Web scraping and HTML parsing |
| Pandas | Data cleaning and transformation |
| Regex | Pattern matching and data extraction |
| Matplotlib | Data visualization |
| Seaborn | Visualization library |
| Jupyter Notebook | Development environment |
| GitHub | Version control and project hosting |

## 📊 Dataset Information

**Data Source:** Flipkart

- Total scraping iterations: 49
- Total collected records: 1,176
- Total features: 11
- File format: CSV

### Dataset Features

| Column | Description |
|---|---|
| Product_Name | Mobile phone model |
| Brand | Extracted manufacturer name |
| Price | Mobile phone price in INR |
| RAM | Random Access Memory |
| Storage | Internal storage capacity |
| Battery | Battery capacity in mAh |
| Front Camera | Front camera resolution |
| Back Camera | Rear camera resolution |
| Discount | Discount percentage |
| Total Ratings | Number of customer ratings |
| Total Reviews | Number of customer reviews |

## 🔄 Project Workflow

```text
Data Collection
       ↓
Web Scraping
       ↓
DataFrame Creation
       ↓
Data Cleaning
       ↓
Data Transformation
       ↓
CSV Export
       ↓
Exploratory Data Analysis
       ↓
Data Visualization
       ↓
Business Insights
```

## 🧹 Data Cleaning & Transformation

The following preprocessing techniques were implemented:

- Standardized mobile phone names.
- Extracted brand names from product names.
- Removed currency symbols and commas from prices.
- Extracted RAM and storage specifications.
- Extracted front and rear camera resolutions.
- Converted battery capacity into numeric values.
- Extracted discount percentages.
- Cleaned customer ratings and reviews.
- Converted columns into appropriate numeric data types.
- Organized the dataset into a structured CSV file.

## 📈 Exploratory Data Analysis

### 1. Brand-wise Pricing Analysis

Compared the average mobile phone prices across brands using a bar chart.

### 2. RAM vs Price Analysis

Used a scatter plot to explore the relationship between RAM capacity and mobile phone prices.

### 3. Storage Capacity Analysis

Analyzed the frequency distribution of different storage capacities.

### 4. Battery Capacity Analysis

Compared battery capacities across selected mobile phone models.

### 5. Discount Analysis

Calculated and visualized average discount percentages across brands.

## 💡 Business Applications

- Competitor pricing analysis.
- Product specification comparison.
- E-commerce market research.
- Promotional discount analysis.
- Consumer purchase decision support.
- Product positioning and pricing strategies.

## ⚠️ Data Quality & Limitations

- The collected dataset contains repeated product records.
- Pagination requires improvement to ensure distinct search pages are collected.
- Some camera and discount values are missing.
- RAM and storage units require further standardization.
- Product prices and discounts may change over time.

These limitations should be considered when interpreting the visualizations and analytical results.

## 🚀 How to Run This Project

### Step 1: Clone the repository

```bash
git clone https://github.com/ibraheem-cell/Flipkart-Mobile-Price-Analysis.git
```

### Step 2: Install the required libraries

```bash
pip install requests beautifulsoup4 pandas matplotlib seaborn jupyter
```

### Step 3: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Open the analysis notebook

Run the notebook cells sequentially to perform web scraping, data preprocessing, and exploratory data analysis.

## 🔮 Future Enhancements

- Improve pagination and automated data collection.
- Implement duplicate detection and removal.
- Add exception handling and logging.
- Standardize mobile phone specifications.
- Perform price segmentation analysis.
- Store collected data in a SQL database.
- Build an interactive Power BI dashboard.
- Develop an automated mobile price monitoring pipeline.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Real-world web scraping.
- HTML parsing and data extraction.
- Data cleaning using Pandas.
- Regular Expressions.
- Data preprocessing and transformation.
- Exploratory Data Analysis.
- Data visualization.
- Identifying real-world data quality challenges.

## 👨‍💻 Author

**Mohammed Ibraheem**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Data Analytics

GitHub: [ibraheem-cell](https://github.com/ibraheem-cell)

---

⭐ If you find this project useful, consider giving this repository a star!
