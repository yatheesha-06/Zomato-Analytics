# 🍽️ Zomato Restaurant Analytics

## 📌 Project Overview

This project focuses on analyzing the Zomato Bangalore Restaurants dataset using Python to explore restaurant ratings, cuisines, pricing, locations, customer votes, and online ordering patterns.

The main objective is to clean and analyze restaurant data, identify meaningful patterns, and generate business insights through data analysis and visualization.

## 🎯 Project Objectives

- Analyze restaurant distribution across different locations.
- Explore restaurant ratings and customer votes.
- Identify popular cuisines.
- Analyze approximate restaurant costs for two people.
- Compare ratings based on online ordering availability.
- Understand restaurant pricing and rating patterns.
- Generate meaningful business insights from the dataset.

## 📂 Dataset Information

**Dataset:** Zomato Bangalore Restaurants

**Source:** [Kaggle – Zomato Bangalore Restaurants Dataset](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants)

The dataset contains restaurant information such as:

- Restaurant Name
- Location
- Online Ordering Availability
- Table Booking Availability
- Ratings
- Votes
- Restaurant Type
- Cuisines
- Approximate Cost for Two People
- Restaurant Category

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Google Colab** – Development environment

## 🧹 Data Cleaning and Preparation

The following data-cleaning activities were performed:

- Removed duplicate records.
- Handled missing values.
- Cleaned restaurant ratings and converted them into numerical values.
- Converted approximate cost and votes into numeric formats.
- Checked and analyzed outliers.
- Prepared the dataset for further analysis.

## 📊 Exploratory Data Analysis (EDA)

The project includes the following analyses:

1. Restaurant distribution by location.
2. Restaurant rating distribution.
3. Popular cuisines analysis.
4. Approximate cost analysis.
5. Online ordering analysis.
6. Table booking analysis.
7. Votes and ratings relationship.
8. Restaurant type analysis.

## ⚙️ Feature Engineering

Created additional features to improve the analysis:

- **Price Category:** Budget, Moderate, Premium, and Unknown.
- **Rating Category:** Low, Average, Good, Excellent, and Not Rated.
- **Popularity Category:** Based on restaurant vote counts.
- **Cuisine Count:** Number of cuisines offered by each restaurant.
- **Restaurant Name Length:** Length of restaurant names.

## 📈 Business Insights

The analysis explores the following business insights:

1. **Restaurant Distribution by Location:** Identifies locations with a higher concentration of listed restaurants.

2. **Cuisine Analysis:** Highlights frequently listed cuisines and provides insights into restaurant variety and competition.

3. **Online Ordering Analysis:** Compares restaurant ratings based on online ordering availability.

4. **Pricing Analysis:** Examines approximate costs for two people across restaurants and locations.

5. **Rating Analysis:** Studies restaurant rating distributions to understand customer feedback patterns.

6. **Votes Analysis:** Explores the relationship between restaurant votes and ratings to understand customer engagement patterns.

### 💡 Business Value

- Helps understand restaurant distribution across different locations.
- Provides insights into cuisine availability and competition.
- Supports comparisons of restaurant pricing and ratings.
- Helps explore customer feedback patterns.
- Provides information that can support restaurant market research and planning.

## 📉 Statistical Analysis

The project also explores statistical techniques:

- Welch's independent t-test to compare ratings of restaurants with and without online ordering.
- Confidence interval analysis.
- Cohen's d effect size.
- Bootstrap analysis.
- Permutation testing.

## 📁 Project Structure

```text
Zomato-Analytics/
│
├── dataset/
│   └── zomato_cleaned.csv
│
├── notebooks/
│   └── Zomato_Restaurant_Analytics.ipynb
│
├── visualizations/
│   ├── location_analysis.png
│   ├── rating_distribution.png
│   ├── price_analysis.png
│   └── correlation_heatmap.png
│
└── README.md
```

## ⚠️ Project Limitations

- The dataset represents historical restaurant listing information.
- It does not contain actual sales or transaction-level order data.
- Customer votes should not be interpreted as actual customer counts.
- Approximate cost for two people does not represent actual revenue.
- The findings should not be treated as current market performance or proof of cause-and-effect relationships.

## 🏁 Conclusion

This project demonstrates practical skills in Python-based data cleaning, exploratory data analysis, feature engineering, statistical analysis, and data visualization.

Through this analysis, I explored restaurant ratings, pricing, cuisines, locations, and online ordering patterns to generate meaningful insights from real-world restaurant listing data.

## 👨‍💻 Author

**Yatheesha Cheepurupalli**

- GitHub: [yatheesha-06](https://github.com/yatheesha-06)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/yatheesha-06)
- Email: yatheeshacheepurupalli@gmail.com

---

⭐ If you find this project useful, feel free to explore the repository!
