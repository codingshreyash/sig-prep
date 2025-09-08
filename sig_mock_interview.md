# SIG QSD 5-Day Prep Guide - Zero to Interview Ready
## Interview: Wednesday, Sept 10th at 2:30 PM

---

## 🎯 Your 5-Day Learning Path

**Day 1 (Saturday):** Foundation - DataFrames & Basic Operations  
**Day 2 (Sunday):** Data Manipulation - Organizing Messy Data  
**Day 3 (Monday):** Advanced Operations - merge_asof & Time Series  
**Day 4 (Tuesday):** Speed Practice - Mock Interview Questions  
**Day 5 (Wednesday AM):** Final Review & Confidence Building  

---

# **Day 1 (Saturday): Foundation Building**
*Time Investment: 4-5 hours*

## **🧠 Core Concepts You Must Understand**

### **1. Python Lists vs NumPy Arrays vs Pandas DataFrames**

#### **The Simple Explanation:**
- **Python List:** Like a shopping list - flexible but slow for math
- **NumPy Array:** Like a calculator's memory - fast math, same data types only
- **Pandas DataFrame:** Like a spreadsheet - best of both worlds for data analysis

```python
import pandas as pd
import numpy as np

# Python List - Slow but flexible
python_list = [1, 2, 3, 4, 5]
print("Python list:", python_list)

# NumPy Array - Fast math, homogeneous data
numpy_array = np.array([1, 2, 3, 4, 5])
print("NumPy array:", numpy_array)

# Pandas DataFrame - Spreadsheet-like, labeled data
df = pd.DataFrame({
    'numbers': [1, 2, 3, 4, 5],
    'names': ['A', 'B', 'C', 'D', 'E']
})
print("Pandas DataFrame:")
print(df)
```

#### **When to Use What:**
```python
# Use Python Lists for:
mixed_data = [1, "hello", 3.14, True]  # Mixed types
flexible_size = []  # When size changes frequently

# Use NumPy Arrays for:
math_operations = np.array([1, 2, 3]) * 2  # Fast mathematical operations
large_numeric_data = np.random.randn(1000000)  # Large numerical datasets

# Use Pandas DataFrames for:
employee_data = pd.DataFrame({  # Structured data with labels
    'name': ['Alice', 'Bob'],
    'salary': [70000, 80000]
})
```

### **2. Creating DataFrames from Messy Data**

#### **Common Interview Pattern:**
"Here are multiple lists of employee data. Create a DataFrame."

```python
# Raw data (typical interview format)
names = ['Alice Johnson', 'Bob Smith', 'Carol Davis']
salaries = [75000, 82000, 68000]
titles = ['Engineer', 'Manager', 'Analyst']
departments = ['Engineering', 'Operations', 'Finance']

# Method 1: Dictionary approach (MOST COMMON)
df = pd.DataFrame({
    'name': names,
    'salary': salaries,
    'title': titles,
    'department': departments
})

# Method 2: From records (when data is grouped by person)
employee_records = [
    {'name': 'Alice Johnson', 'salary': 75000, 'title': 'Engineer'},
    {'name': 'Bob Smith', 'salary': 82000, 'title': 'Manager'},
    {'name': 'Carol Davis', 'salary': 68000, 'title': 'Analyst'}
]
df = pd.DataFrame(employee_records)

# Method 3: From lists of lists
data = [
    ['Alice Johnson', 75000, 'Engineer'],
    ['Bob Smith', 82000, 'Manager'],
    ['Carol Davis', 68000, 'Analyst']
]
df = pd.DataFrame(data, columns=['name', 'salary', 'title'])
```

### **3. Essential DataFrame Operations**

```python
# Create sample data for practice
df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Carol', 'David', 'Eve'],
    'salary': [75000, 82000, 68000, 90000, 72000],
    'title': ['Engineer', 'Manager', 'Analyst', 'Director', 'Engineer'],
    'department': ['Eng', 'Ops', 'Finance', 'Eng', 'Eng'],
    'years_exp': [3, 8, 2, 12, 5]
})

# EXPLORATION (always start here)
print(df.head())          # First 5 rows
print(df.info())          # Data types and missing values
print(df.describe())      # Summary statistics
print(df.shape)           # (rows, columns)

# FILTERING (very common in interviews)
high_earners = df[df['salary'] > 75000]
engineers = df[df['title'] == 'Engineer']
experienced_engineers = df[(df['title'] == 'Engineer') & (df['years_exp'] > 3)]

# SORTING
df_sorted = df.sort_values('salary', ascending=False)
df_multi_sort = df.sort_values(['department', 'salary'], ascending=[True, False])

# ADDING COLUMNS
df['salary_per_year_exp'] = df['salary'] / df['years_exp']
df['is_senior'] = df['years_exp'] > 5
df['salary_category'] = pd.cut(df['salary'], bins=3, labels=['Low', 'Medium', 'High'])
```

---

## **📝 Day 1 Practice Problems**

### **Problem 1: Employee Data Organization**
```python
# You're given this messy data about employees:
employee_ids = [101, 102, 103, 104, 105]
first_names = ['John', 'Sarah', 'Mike', 'Lisa', 'Tom']
last_names = ['Smith', 'Johnson', 'Brown', 'Davis', 'Wilson']
base_salaries = [65000, 72000, 58000, 85000, 70000]
bonus_percentages = [10, 15, 8, 20, 12]
start_dates = ['2020-01-15', '2019-03-22', '2021-07-10', '2018-11-05', '2020-09-30']

# TODO: Create a DataFrame with all this information
# TODO: Add a 'full_name' column combining first and last names
# TODO: Add a 'total_compensation' column (base + bonus)
# TODO: Add a 'tenure_years' column (years since start date)
# TODO: Filter employees with >2 years tenure and >70k total comp
```

### **Problem 2: Sales Data Cleanup**
```python
# Raw sales data (lists within lists)
sales_data = [
    ['Q1', 'Product A', 15000, 50],
    ['Q1', 'Product B', 12000, 30],
    ['Q2', 'Product A', 18000, 60],
    ['Q2', 'Product B', 14000, 35],
    ['Q3', 'Product A', 16000, 55],
    ['Q3', 'Product B', 13000, 32]
]

# TODO: Create DataFrame with columns: quarter, product, revenue, units_sold
# TODO: Add 'revenue_per_unit' column
# TODO: Find which quarter had highest total revenue
# TODO: Find which product has better revenue per unit on average
```

---

# **Day 2 (Sunday): Data Manipulation Mastery**
*Time Investment: 4-5 hours*

## **🔧 Advanced DataFrame Operations**

### **1. Groupby Operations (Interview Favorite)**

```python
# Sample company data
df = pd.DataFrame({
    'employee': ['Alice', 'Bob', 'Carol', 'David', 'Eve', 'Frank'],
    'department': ['Engineering', 'Sales', 'Engineering', 'Sales', 'Marketing', 'Engineering'],
    'salary': [75000, 65000, 80000, 70000, 60000, 85000],
    'performance_score': [8.5, 7.2, 9.1, 8.0, 7.8, 9.3],
    'years_experience': [3, 5, 7, 4, 2, 8]
})

# Basic groupby patterns
dept_stats = df.groupby('department').agg({
    'salary': ['mean', 'median', 'std'],
    'performance_score': 'mean',
    'years_experience': ['min', 'max']
})

# Custom aggregations
def salary_range(x):
    return x.max() - x.min()

custom_stats = df.groupby('department').agg({
    'salary': ['mean', salary_range],
    'performance_score': lambda x: x.quantile(0.75)
})

# Multiple grouping columns
df['experience_level'] = pd.cut(df['years_experience'], 
                               bins=[0, 3, 6, float('inf')], 
                               labels=['Junior', 'Mid', 'Senior'])
multi_group = df.groupby(['department', 'experience_level'])['salary'].mean()
```

### **2. Merging and Joining DataFrames**

```python
# Employee basic info
employees = pd.DataFrame({
    'emp_id': [1, 2, 3, 4],
    'name': ['Alice', 'Bob', 'Carol', 'David'],
    'department': ['Engineering', 'Sales', 'Engineering', 'Sales']
})

# Salary information (separate dataset)
salaries = pd.DataFrame({
    'emp_id': [1, 2, 3, 4, 5],  # Note: emp_id 5 has no match
    'base_salary': [75000, 65000, 80000, 70000, 90000],
    'bonus': [7500, 6500, 8000, 7000, 9000]
})

# Different types of merges
inner_merge = pd.merge(employees, salaries, on='emp_id', how='inner')  # Only matching
left_merge = pd.merge(employees, salaries, on='emp_id', how='left')    # Keep all employees
outer_merge = pd.merge(employees, salaries, on='emp_id', how='outer')  # Keep all records

# When column names don't match
projects = pd.DataFrame({
    'employee_id': [1, 2, 3],  # Different column name
    'project': ['ProjectX', 'ProjectY', 'ProjectZ']
})
merged = pd.merge(employees, projects, left_on='emp_id', right_on='employee_id')
```

### **3. Time Series Basics (Important for SIG)**

```python
# Creating time series data
dates = pd.date_range('2024-01-01', periods=10, freq='D')
stock_data = pd.DataFrame({
    'date': dates,
    'price': [100, 102, 98, 105, 103, 107, 104, 108, 106, 110],
    'volume': [1000, 1200, 800, 1500, 1100, 1300, 900, 1400, 1000, 1600]
})

# Time-based operations
stock_data['date'] = pd.to_datetime(stock_data['date'])
stock_data['day_of_week'] = stock_data['date'].dt.day_name()
stock_data['price_change'] = stock_data['price'].pct_change()
stock_data['rolling_avg'] = stock_data['price'].rolling(window=3).mean()

# Filtering by date
recent_data = stock_data[stock_data['date'] >= '2024-01-05']
```

---

## **📝 Day 2 Practice Problems**

### **Problem 3: Multi-Dataset Integration**
```python
# You have three separate data sources:

# Customer information
customers = [
    {'customer_id': 1, 'name': 'ABC Corp', 'industry': 'Tech'},
    {'customer_id': 2, 'name': 'XYZ Inc', 'industry': 'Finance'},
    {'customer_id': 3, 'name': 'DEF LLC', 'industry': 'Healthcare'}
]

# Orders data
orders = [
    [1, 1, 15000, '2024-01-15'],  # order_id, customer_id, amount, date
    [2, 2, 22000, '2024-01-20'],
    [3, 1, 8000, '2024-02-01'],
    [4, 3, 30000, '2024-02-10'],
    [5, 2, 18000, '2024-02-15']
]

# Product categories
order_products = {
    'order_id': [1, 2, 3, 4, 5],
    'product_category': ['Software', 'Consulting', 'Software', 'Equipment', 'Consulting']
}

# TODO: Create three separate DataFrames
# TODO: Merge them into one comprehensive dataset
# TODO: Calculate total revenue by industry
# TODO: Find average order size by product category
# TODO: Identify top customer by total spend
```

### **Problem 4: Sales Performance Analysis**
```python
# Monthly sales data for different regions
sales_q1 = [
    ['North', 'January', 50000],
    ['South', 'January', 45000],
    ['East', 'January', 52000],
    ['West', 'January', 48000],
    ['North', 'February', 55000],
    ['South', 'February', 47000],
    ['East', 'February', 54000],
    ['West', 'February', 51000]
]

# TODO: Create DataFrame with proper column names
# TODO: Add a 'quarter' column (all Q1 for this data)
# TODO: Calculate month-over-month growth rate by region
# TODO: Find which region has most consistent performance (lowest std dev)
# TODO: Create a pivot table showing regions as rows, months as columns
```

---

# **Day 3 (Monday): Advanced Operations & merge_asof**
*Time Investment: 4-5 hours*

## **🚀 Critical Interview Skills**

### **1. The merge_asof Function (MOST IMPORTANT)**

#### **Why merge_asof Exists:**
```python
# The problem: You have trades and quotes at different times
trades = pd.DataFrame({
    'time': ['09:30:15', '09:30:47', '09:31:23'],
    'symbol': ['AAPL', 'AAPL', 'AAPL'],
    'price': [150.25, 150.30, 150.18],
    'quantity': [100, 200, 150]
})

quotes = pd.DataFrame({
    'time': ['09:30:10', '09:30:45', '09:31:20'],
    'symbol': ['AAPL', 'AAPL', 'AAPL'],
    'bid': [150.20, 150.25, 150.15],
    'ask': [150.25, 150.30, 150.20]
})

# Convert to datetime (ALWAYS REQUIRED)
trades['time'] = pd.to_datetime('2024-01-01 ' + trades['time'])
quotes['time'] = pd.to_datetime('2024-01-01 ' + quotes['time'])

# MUST sort before merge_asof (CRITICAL STEP)
trades = trades.sort_values('time')
quotes = quotes.sort_values('time')

# merge_asof finds the most recent quote before each trade
merged = pd.merge_asof(trades, quotes, on='time', by='symbol')
print(merged)
```

#### **Step-by-Step merge_asof Process:**
1. **Sort both DataFrames** by the time column
2. **Understand the direction:** 'backward' (default) looks for previous values
3. **Use 'by' parameter** for grouping (like symbol)
4. **Add tolerance** if needed for time limits

```python
# Complete merge_asof example
def merge_trades_quotes(trades_df, quotes_df, tolerance_minutes=None):
    """
    Professional merge_asof implementation
    """
    # Step 1: Sort both DataFrames
    trades_sorted = trades_df.sort_values(['symbol', 'time'])
    quotes_sorted = quotes_df.sort_values(['symbol', 'time'])
    
    # Step 2: Set up merge parameters
    merge_params = {
        'left': trades_sorted,
        'right': quotes_sorted,
        'on': 'time',
        'by': 'symbol',
        'suffixes': ('_trade', '_quote')
    }
    
    # Step 3: Add tolerance if specified
    if tolerance_minutes:
        merge_params['tolerance'] = pd.Timedelta(minutes=tolerance_minutes)
    
    # Step 4: Perform merge
    return pd.merge_asof(**merge_params)
```

### **2. Advanced Filtering and Boolean Logic**

```python
# Complex filtering scenarios
df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Carol', 'David', 'Eve'],
    'salary': [75000, 82000, 68000, 90000, 72000],
    'department': ['Engineering', 'Sales', 'Finance', 'Engineering', 'Marketing'],
    'performance': [8.5, 7.2, 9.1, 8.8, 7.8],
    'years_exp': [3, 8, 2, 12, 5]
})

# Multiple conditions
high_performers = df[
    (df['performance'] > 8.0) & 
    (df['salary'] > 70000) & 
    (df['years_exp'] > 2)
]

# Using isin() for multiple values
tech_depts = df[df['department'].isin(['Engineering', 'Finance'])]

# String operations
engineers = df[df['department'].str.contains('Eng')]

# Quantile-based filtering
top_quartile_salary = df[df['salary'] > df['salary'].quantile(0.75)]
```

### **3. Efficient Operations (NumPy vs Pandas)**

```python
import time

# When to use NumPy (faster for mathematical operations)
large_array = np.random.randn(1000000)

# NumPy operation (faster)
start = time.time()
numpy_result = np.mean(large_array ** 2)
numpy_time = time.time() - start

# Pandas operation (slower for pure math)
series = pd.Series(large_array)
start = time.time()
pandas_result = (series ** 2).mean()
pandas_time = time.time() - start

print(f"NumPy time: {numpy_time:.4f}s")
print(f"Pandas time: {pandas_time:.4f}s")

# When to use Pandas (better for labeled data)
df = pd.DataFrame({
    'group': np.random.choice(['A', 'B', 'C'], 1000000),
    'value': np.random.randn(1000000)
})

# Pandas excels at groupby operations
grouped_result = df.groupby('group')['value'].mean()  # Easy with Pandas
# This would be much more complex with pure NumPy
```

---

## **📝 Day 3 Practice Problems**

### **Problem 5: Time Series Merging (Critical for SIG)**
```python
# Stock trade data
trades = pd.DataFrame({
    'timestamp': ['2024-01-01 09:30:15', '2024-01-01 09:30:47', 
                  '2024-01-01 09:31:23', '2024-01-01 09:31:55'],
    'symbol': ['TSLA', 'TSLA', 'TSLA', 'TSLA'],
    'trade_price': [200.25, 200.30, 200.18, 200.35],
    'quantity': [100, 200, 150, 300]
})

# Market quote data (bid/ask prices)
quotes = pd.DataFrame({
    'timestamp': ['2024-01-01 09:30:10', '2024-01-01 09:30:45', 
                  '2024-01-01 09:31:20', '2024-01-01 09:31:50'],
    'symbol': ['TSLA', 'TSLA', 'TSLA', 'TSLA'],
    'bid_price': [200.20, 200.25, 200.15, 200.30],
    'ask_price': [200.25, 200.30, 200.20, 200.35]
})

# TODO: Convert timestamps to datetime
# TODO: Implement merge_asof to match quotes to trades
# TODO: Calculate bid-ask spread for each trade
# TODO: Calculate how much each trade was above/below midpoint
# TODO: Find average spread and total traded volume
```

### **Problem 6: Complex Data Aggregation**
```python
# E-commerce transaction data
transactions = [
    ['T001', 'C001', 'P001', 2, 25.50, '2024-01-15 10:30:00'],
    ['T002', 'C002', 'P002', 1, 45.00, '2024-01-15 11:15:00'],
    ['T003', 'C001', 'P003', 3, 15.25, '2024-01-15 14:20:00'],
    ['T004', 'C003', 'P001', 1, 25.50, '2024-01-16 09:45:00'],
    ['T005', 'C002', 'P002', 2, 45.00, '2024-01-16 16:30:00']
]

columns = ['transaction_id', 'customer_id', 'product_id', 'quantity', 'unit_price', 'timestamp']

# TODO: Create DataFrame with proper column names
# TODO: Add 'total_amount' column (quantity * unit_price)
# TODO: Add 'date' column extracted from timestamp
# TODO: Calculate daily revenue
# TODO: Find top customers by total spend
# TODO: Calculate average order value by customer
# TODO: Identify best-selling products by quantity
```

---

# **Day 4 (Tuesday): Speed Practice & Mock Interviews**
*Time Investment: 5-6 hours*

## **⚡ Speed Training Exercises**

### **Exercise Set 1: Data Creation Speed Test (10 minutes each)**

#### **Speed Challenge 1: Employee Database**
```python
# Given these lists, create a comprehensive employee DataFrame in under 10 minutes:
employee_ids = list(range(1001, 1011))
first_names = ['John', 'Sarah', 'Mike', 'Lisa', 'Tom', 'Emma', 'David', 'Anna', 'Chris', 'Julia']
last_names = ['Smith', 'Johnson', 'Brown', 'Davis', 'Wilson', 'Moore', 'Taylor', 'Anderson', 'Thomas', 'Jackson']
departments = ['Engineering', 'Sales', 'Marketing', 'Finance', 'Engineering', 'Sales', 'Operations', 'Finance', 'Engineering', 'Marketing']
salaries = [75000, 65000, 58000, 82000, 78000, 62000, 70000, 85000, 80000, 60000]
hire_dates = ['2020-01-15', '2019-03-22', '2021-07-10', '2018-11-05', '2020-09-30', '2021-02-14', '2019-08-12', '2018-06-18', '2020-05-25', '2021-11-08']

# Tasks (complete all in 10 minutes):
# 1. Create DataFrame
# 2. Add full_name column
# 3. Add years_employed column (from hire_date to now)
# 4. Add salary_category (Low: <65k, Medium: 65k-75k, High: >75k)
# 5. Filter employees hired after 2020 with salary > 70k
# 6. Group by department and calculate average salary
```

#### **Speed Challenge 2: Sales Data Transformation**
```python
# Raw sales data (nested structure)
sales_data = {
    'Q1': {
        'North': [15000, 16000, 17000],  # Jan, Feb, Mar
        'South': [12000, 13000, 14000],
        'East': [18000, 19000, 20000],
        'West': [14000, 15000, 16000]
    },
    'Q2': {
        'North': [17000, 18000, 19000],  # Apr, May, Jun
        'South': [14000, 15000, 16000],
        'East': [20000, 21000, 22000],
        'West': [16000, 17000, 18000]
    }
}

# Tasks (complete in 10 minutes):
# 1. Transform into a DataFrame with columns: quarter, region, month, sales
# 2. Add month names (Jan, Feb, Mar, etc.)
# 3. Calculate quarter-over-quarter growth by region
# 4. Find best performing region overall
# 5. Create pivot table: regions as rows, quarters as columns
```

### **Exercise Set 2: merge_asof Speed Test (15 minutes each)**

#### **Speed Challenge 3: Trading Data Integration**
```python
# Market trades
trades_data = [
    ['2024-01-01 09:30:15.123', 'AAPL', 150.25, 100, 'BUY'],
    ['2024-01-01 09:30:47.456', 'AAPL', 150.30, 200, 'SELL'],
    ['2024-01-01 09:31:23.789', 'MSFT', 300.50, 150, 'BUY'],
    ['2024-01-01 09:31:55.012', 'AAPL', 150.18, 300, 'BUY'],
    ['2024-01-01 09:32:12.345', 'MSFT', 300.45, 250, 'SELL']
]

# Market quotes
quotes_data = [
    ['2024-01-01 09:30:10.000', 'AAPL', 150.20, 150.25],
    ['2024-01-01 09:30:45.000', 'AAPL', 150.25, 150.30],
    ['2024-01-01 09:31:20.000', 'MSFT', 300.45, 300.50],
    ['2024-01-01 09:31:50.000', 'AAPL', 150.15, 150.20],
    ['2024-01-01 09:32:10.000', 'MSFT', 300.40, 300.45]
]

# Tasks (complete in 15 minutes):
# 1. Create properly formatted DataFrames with correct column names
# 2. Convert timestamps to datetime
# 3. Implement merge_asof to match quotes to trades
# 4. Calculate execution quality: trade_price vs quote_midpoint
# 5. Calculate average bid-ask spread by symbol
# 6. Identify trades that got better than quoted prices
```

---

## **🎯 Full Mock Interview Questions**

### **Mock Interview 1: Customer Analytics (45 minutes)**

```python
# You work for an e-commerce company. Given the following data:

# Customer registration data
customers = [
    [1, 'Alice', 'Smith', 'alice@email.com', '2023-01-15', 'Premium'],
    [2, 'Bob', 'Johnson', 'bob@email.com', '2023-02-20', 'Standard'],
    [3, 'Carol', 'Davis', 'carol@email.com', '2023-03-10', 'Premium'],
    [4, 'David', 'Wilson', 'david@email.com', '2023-04-05', 'Standard'],
    [5, 'Eve', 'Brown', 'eve@email.com', '2023-05-12', 'Premium']
]

# Purchase history (separate lists)
purchase_ids = [101, 102, 103, 104, 105, 106, 107, 108, 109, 110]
customer_ids = [1, 2, 1, 3, 2, 4, 1, 3, 5, 2]
purchase_dates = ['2023-06-01', '2023-06-02', '2023-06-15', '2023-06-20', '2023-07-01', '2023-07-05', '2023-07-10', '2023-07-15', '2023-07-20', '2023-08-01']
amounts = [125.50, 89.99, 250.00, 175.25, 95.75, 310.00, 85.50, 425.75, 150.00, 75.25]
product_categories = ['Electronics', 'Clothing', 'Electronics', 'Home', 'Clothing', 'Electronics', 'Books', 'Home', 'Electronics', 'Books']

# Support tickets
tickets = pd.DataFrame({
    'ticket_id': [501, 502, 503, 504, 505],
    'customer_id': [1, 3, 2, 1, 4],
    'issue_type': ['Shipping', 'Product', 'Billing', 'Product', 'Shipping'],
    'resolution_time_hours': [24, 48, 12, 36, 18]
})

# Questions to answer:
"""
1. Create a comprehensive customer DataFrame from the given data
2. Calculate total lifetime value (LTV) for each customer
3. Analyze purchase patterns by customer tier (Premium vs Standard)
4. Identify customers who haven't made recent purchases (>30 days)
5. Calculate average resolution time by issue type
6. Find correlation between customer tier and support ticket frequency
7. Create a customer health score combining LTV and support tickets
"""
```

### **Mock Interview 2: Financial Trading Data (45 minutes)**

```python
# Trading system data for algorithmic trading analysis

# Trade executions
executions = [
    ['E001', '2024-01-15 09:30:15.123', 'TSLA', 'BUY', 200.25, 100],
    ['E002', '2024-01-15 09:30:47.456', 'TSLA', 'SELL', 200.30, 200], 
    ['E003', '2024-01-15 09:31:23.789', 'AAPL', 'BUY', 150.50, 150],
    ['E004', '2024-01-15 09:31:55.012', 'TSLA', 'BUY', 200.18, 300],
    ['E005', '2024-01-15 09:32:12.345', 'AAPL', 'SELL', 150.45, 250]
]

# Market data (bid/ask quotes)
market_quotes = pd.DataFrame({
    'timestamp': ['2024-01-15 09:30:10.000', '2024-01-15 09:30:45.000', 
                  '2024-01-15 09:31:20.000', '2024-01-15 09:31:50.000', 
                  '2024-01-15 09:32:10.000'],
    'symbol': ['TSLA', 'TSLA', 'AAPL', 'TSLA', 'AAPL'],
    'bid_price': [200.20, 200.25, 150.45, 200.15, 150.40],
    'ask_price': [200.25, 200.30, 150.50, 200.20, 150.45],
    'bid_size': [500, 300, 400, 600, 350],
    'ask_size': [400, 450, 300, 500, 400]
})

# Strategy signals (from trading algorithm)
strategy_signals = [
    ['S001', '2024-01-15 09:30:10', 'TSLA', 'BUY', 0.75],   # signal_id, time, symbol, direction, confidence
    ['S002', '2024-01-15 09:30:45', 'TSLA', 'SELL', 0.82],
    ['S003', '2024-01-15 09:31:15', 'AAPL', 'BUY', 0.68],
    ['S004', '2024-01-15 09:31:45', 'TSLA', 'BUY', 0.91],
    ['S005', '2024-01-15 09:32:05', 'AAPL', 'SELL', 0.77]
]

# Questions to answer:
"""
1. Create properly formatted DataFrames for all datasets
2. Use merge_asof to match executions with market quotes
3. Calculate execution quality: how far from midpoint were trades?
4. Match strategy signals with actual executions (time-based matching)
5. Calculate strategy performance: signal accuracy and profitability
6. Analyze bid-ask spreads by symbol and time
7. Identify potential arbitrage opportunities
8. Calculate slippage (difference between signal time quote and execution price)
"""
```

---

## **📊 Common Interview Question Patterns**

### **Pattern 1: "Clean and Organize This Messy Data"**
```python
# Typical format they give you:
raw_employee_data = """
John Smith, Engineering, 75000, 2020-01-15
Sarah Johnson, Sales, 65000, 2019-03-22  
Mike Brown, Engineering, 80000, 2021-07-10
Lisa Davis, Finance, 85000, 2018-11-05
"""

# What they want you to do:
def clean_employee_data(raw_data):
    lines = raw_data.strip().split('\n')
    employees = []
    for line in lines:
        parts = [part.strip() for part in line.split(',')]
        employees.append({
            'name': parts[0],
            'department': parts[1],
            'salary': int(parts[2]),
            'hire_date': parts[3]
        })
    return pd.DataFrame(employees)

# Always follow this pattern:
# 1. Parse the raw data
# 2. Create structured dictionary/list
# 3. Convert to DataFrame
# 4. Add any calculated columns they ask for
```

### **Pattern 2: "Combine Multiple Data Sources"**
```python
# They give you 2-3 related datasets
# Your job: create one comprehensive dataset

def combine_datasets(employees_df, salaries_df, performance_df):
    # Step 1: Merge employees with salaries
    emp_sal = pd.merge(employees_df, salaries_df, on='employee_id', how='left')
    
    # Step 2: Add performance data
    complete_data = pd.merge(emp_sal, performance_df, on='employee_id', how='left')
    
    # Step 3: Add calculated columns
    complete_data['total_comp'] = complete_data['salary'] + complete_data['bonus']
    complete_data['performance_tier'] = pd.cut(complete_data['score'], 
                                              bins=[0, 6, 8, 10], 
                                              labels=['Below', 'Meets', 'Exceeds'])
    
    return complete_data
```

### **Pattern 3: "Find Insights in the Data"**
```python
# Common questions after data cleaning:
def analyze_employee_data(df):
    insights = {}
    
    # 1. Basic statistics
    insights['total_employees'] = len(df)
    insights['avg_salary'] = df['salary'].mean()
    
    # 2. Groupby analysis
    insights['dept_stats'] = df.groupby('department').agg({
        'salary': ['mean', 'count'],
        'performance_score': 'mean'
    })
    
    # 3. Top performers
    insights['top_performers'] = df.nlargest(5, 'performance_score')[['name', 'performance_score']]
    
    # 4. Filtering analysis
    insights['high_performers'] = df[df['performance_score'] > 8]
    
    return insights
```

---

# **Day 5 (Wednesday AM): Final Review & Confidence**
*Time Investment: 2-3 hours before interview*

## **🔥 Last-Minute Essentials**

### **Speed Reference Sheet**
```python
# MUST-KNOW Syntax (memorize these)

# DataFrame creation from lists
df = pd.DataFrame({'col1': list1, 'col2': list2})
df = pd.DataFrame(list_of_lists, columns=['col1', 'col2'])
df = pd.DataFrame(list_of_dicts)

# Essential operations
df.head()                           # First 5 rows
df.info()                          # Data types and nulls
df.describe()                      # Summary statistics
df.shape                           # (rows, columns)

# Filtering
df[df['column'] > value]           # Single condition
df[(df['col1'] > val1) & (df['col2'] == val2)]  # Multiple conditions
df[df['column'].isin([val1, val2])]             # Multiple values

# Sorting
df.sort_values('column')           # Single column
df.sort_values(['col1', 'col2'], ascending=[True, False])  # Multiple

# Groupby
df.groupby('column').agg({'col2': 'mean', 'col3': ['sum', 'count']})

# Adding columns
df['new_col'] = df['col1'] + df['col2']
df['category'] = df['value'].apply(lambda x: 'High' if x > 100 else 'Low')

# Time operations
df['date'] = pd.to_datetime(df['date_string'])
df['year'] = df['date'].dt.year

# merge_asof (CRITICAL)
df1_sorted = df1.sort_values(['group_col', 'time_col'])
df2_sorted = df2.sort_values(['group_col', 'time_col'])
merged = pd.merge_asof(df1_sorted, df2_sorted, on='time_col', by='group_col')
```

### **Common Error Patterns & Fixes**
```python
# Error 1: Forgetting to sort before merge_asof
# FIX: Always sort both DataFrames first
df1 = df1.sort_values(['symbol', 'timestamp'])
df2 = df2.sort_values(['symbol', 'timestamp'])

# Error 2: Wrong data types for datetime
# FIX: Convert strings to datetime
df['timestamp'] = pd.to_datetime(df['timestamp'])

# Error 3: Column name conflicts in merges
# FIX: Use suffixes parameter
merged = pd.merge(df1, df2, on='key', suffixes=('_left', '_right'))

# Error 4: Not handling missing values
# FIX: Check for nulls and handle appropriately
print(df.isnull().sum())
df = df.dropna()  # or df.fillna(0)

# Error 5: Inefficient operations on large data
# FIX: Use vectorized operations instead of loops
df['new_col'] = np.where(df['condition'], 'A', 'B')  # Not a for loop
```

### **Interview Day Strategy**

#### **First 5 Minutes:**
1. **Read the entire problem** before coding anything
2. **Ask clarifying questions** about data format and expected output
3. **Plan your approach** out loud

#### **During Coding:**
1. **Start with data exploration:** `df.head()`, `df.info()`, `df.describe()`
2. **Work incrementally:** build one piece at a time
3. **Test frequently:** check your results after each step
4. **Explain your thinking** as you code

#### **If You Get Stuck:**
1. **Describe what you're trying to do** in plain English
2. **Break the problem into smaller pieces**
3. **Ask for hints** rather than staying silent
4. **Keep moving:** partial credit is better than no progress

---

## **💡 Key Concepts to Emphasize**

### **Why NumPy Arrays vs Python Lists:**
```python
# Python Lists - Flexible but slow
python_list = [1, 2, 3, 4, 5]
# - Can hold mixed data types
# - Slow for mathematical operations
# - Use when: data types vary, frequent insertions/deletions

# NumPy Arrays - Fast but homogeneous
numpy_array = np.array([1, 2, 3, 4, 5])
# - All elements same type
# - Vectorized operations (MUCH faster for math)
# - Less memory usage
# - Use when: numerical computations, large datasets, mathematical operations

# Example of speed difference
large_list = list(range(1000000))
large_array = np.array(large_list)

# Python list operation (slow)
list_squared = [x**2 for x in large_list]

# NumPy operation (fast)
array_squared = large_array ** 2
```

### **When to Use Each Data Structure:**
```python
# Use Python Lists when:
mixed_data = [1, "hello", 3.14, True]
shopping_cart = []  # Frequently adding/removing items

# Use NumPy Arrays when:
stock_prices = np.array([100, 101, 99, 102, 98])  # Mathematical operations
correlation_matrix = np.corrcoef(data)            # Linear algebra

# Use Pandas DataFrames when:
employee_data = pd.DataFrame({                     # Structured, labeled data
    'name': ['Alice', 'Bob'],
    'salary': [70000, 80000]
})
time_series = pd.DataFrame({                       # Time-indexed data
    'date': pd.date_range('2024-01-01', periods=10),
    'value': np.random.randn(10)
})
```

---

## **🎯 Final Confidence Checklist**

### **Before You Walk Into the Interview:**

**✅ Core Skills Check:**
- [ ] Can create DataFrame from multiple lists in under 2 minutes
- [ ] Can implement merge_asof without looking at documentation  
- [ ] Can explain the difference between Python lists, NumPy arrays, and Pandas DataFrames
- [ ] Can use groupby with multiple aggregation functions
- [ ] Can filter data with complex boolean conditions
- [ ] Can add calculated columns efficiently

**✅ Speed Check:**
- [ ] Can complete basic data exploration (head, info, describe) in under 1 minute
- [ ] Can sort and merge two DataFrames in under 3 minutes
- [ ] Can create summary statistics by groups in under 2 minutes

**✅ Problem-Solving Check:**
- [ ] Can break down complex problems into simple steps
- [ ] Can explain your approach before coding
- [ ] Can debug errors systematically
- [ ] Can handle missing or messy data

---

## **🚀 Day 5 Final Practice (2 hours before interview)**

### **Speed Drill 1: Complete in 15 minutes**
```python
# Raw customer order data
orders = [
    [1, 'C001', '2024-01-15', 150.50, 'Electronics'],
    [2, 'C002', '2024-01-15', 89.99, 'Clothing'],
    [3, 'C001', '2024-01-16', 200.00, 'Electronics'],
    [4, 'C003', '2024-01-16', 45.75, 'Books'],
    [5, 'C002', '2024-01-17', 125.25, 'Home']
]

customers = [
    ['C001', 'Alice Johnson', 'Premium', '2023-01-15'],
    ['C002', 'Bob Smith', 'Standard', '2023-06-20'],
    ['C003', 'Carol Davis', 'Premium', '2023-03-10']
]

# Tasks:
# 1. Create DataFrames with proper column names
# 2. Merge orders with customer data
# 3. Calculate total spend by customer tier
# 4. Find average order value by category
# 5. Identify customers with multiple orders
```

### **Speed Drill 2: Complete in 10 minutes**
```python
# Time series data merging
trades = [
    ['09:30:15', 'AAPL', 150.25, 100],
    ['09:30:47', 'AAPL', 150.30, 200],
    ['09:31:23', 'AAPL', 150.18, 150]
]

quotes = [
    ['09:30:10', 'AAPL', 150.20, 150.25],
    ['09:30:45', 'AAPL', 150.25, 150.30],
    ['09:31:20', 'AAPL', 150.15, 150.20]
]

# Tasks:
# 1. Create DataFrames with timestamp, symbol, price columns
# 2. Convert timestamps to datetime
# 3. Implement merge_asof correctly
# 4. Calculate midpoint and spread
```

---

## **🎯 Interview Day Mantras**

1. **"Sort before merge_asof"** - Say this every time you see time-series data
2. **"Explore first, code second"** - Always start with df.head(), df.info()
3. **"Break it down"** - Complex problems become simple when split into pieces
4. **"Explain as I go"** - Talk through your thinking process
5. **"Test frequently"** - Check results after each step

---

**You've got this! 🚀 Remember: they want to see your problem-solving process, not just perfect code. Show your thinking, ask questions, and stay calm. The preparation you've done will carry you through!**

**Good luck on Wednesday! 🍀**