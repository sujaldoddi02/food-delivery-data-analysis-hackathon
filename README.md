# Food Delivery Data Analysis Hackathon

## About the Project
This project was done as part of a data analysis hackathon.  
The main objective was to combine data coming from different sources and
analyze it to answer business-related questions.

The dataset simulates a real food delivery platform where orders,
users, and restaurants are stored separately.

---

## Datasets Used
- `orders.csv` – Contains order-level transactional data
- `users.json` – Contains user information such as city and membership type
- `restaurants.sql` – Contains restaurant details like cuisine and ratings

---

## Tools Used
- Python
- Pandas
- SQLite
- Jupyter Notebook

---

## Data Preparation
- Loaded data from CSV, JSON, and SQL formats
- Performed LEFT JOIN operations to merge all datasets
- Orders data was treated as the base table to ensure no order was lost
- Created a single final dataset for analysis

---

## Analysis Performed
- Identified city-wise revenue trends
- Analyzed cuisine-wise average order value
- Compared spending behavior of Gold vs Regular users
- Studied overall order and revenue patterns

---

## Output File
- `final_food_delivery_dataset.csv` – Final merged dataset used for answering all questions

---

## How to Run
1. Open `analysis.ipynb` in Jupyter Notebook
2. Run all cells in order
3. Use the generated dataset to perform analysis and answer questions

---

## What I Learned
- Handling multiple data formats in Python
- Performing joins and aggregations using Pandas
- Thinking from a business and analytical perspective
- Structuring a data analysis project clearly
