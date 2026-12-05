<p align="center">
  <img src="banner.svg" alt="Cafe Sales EDA banner" width="100%">
</p>

# Cafe Sales: Data Cleaning & EDA

**Goal:** turn the raw file `dirty_cafe.csv` into a clean, reliable dataset that is ready for analysis and visualization.

**Workflow**
1. Setup and data loading
2. First look at the data
3. Standardize invalid values
4. Fix data types
5. Recover missing prices, quantities and totals
6. Recover missing item names
7. Handle categorical columns
8. Handle dates
9. Validate the results
10. Save the clean data
11. Questions for visualization

> Run the notebook from top to bottom (**Runtime → Restart and run all**).

## 1. Setup and Data Loading
- **pandas** is used to work with tables (DataFrames).
- **numpy** provides `np.nan`, the standard marker for a missing value.

````python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
````

We keep the original data in `raw` and do all the cleaning on a copy called `df`.
This lets us compare *before* and *after* at any time.

````python
df = pd.read_csv("/content/dirty_cafe.csv")
df.head()
````

**Output:**

````text
  Transaction ID    Item Quantity Price Per Unit Total Spent  Payment Method  \
0    TXN_1961373  Coffee        2            2.0         4.0     Credit Card   
1    TXN_4977031    Cake        4            3.0        12.0            Cash   
2    TXN_4271903  Cookie        4            1.0       ERROR     Credit Card   
3    TXN_7034554   Salad        2            5.0        10.0         UNKNOWN   
4    TXN_3160411  Coffee        2            2.0         4.0  Digital Wallet   

   Location Transaction Date  
0  Takeaway       2023-09-08  
1  In-store       2023-05-16  
2  In-store       2023-07-19  
3   UNKNOWN       2023-04-27  
4  In-store       2023-06-11
````

## 2. First Look at the Data
Before changing anything, we need to understand the shape, column types and problems.

````python
print("Rows, Columns:", df.shape)
df.info()
````

**Output:**

````text
Rows, Columns: (10000, 8)
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 10000 entries, 0 to 9999
Data columns (total 8 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   Transaction ID    10000 non-null  object
 1   Item              9667 non-null   object
 2   Quantity          9862 non-null   object
 3   Price Per Unit    9821 non-null   object
 4   Total Spent       9827 non-null   object
 5   Payment Method    7421 non-null   object
 6   Location          6735 non-null   object
 7   Transaction Date  9841 non-null   object
dtypes: object(8)
memory usage: 625.1+ KB
````

`describe(include="all")` summarizes every column: numerical and categorical data

````python
df.describe(include="all")
````

**Output:**

````text
       Transaction ID   Item Quantity Price Per Unit Total Spent  \
count           10000   9667     9862           9821        9827   
unique          10000     10        7              8          19   
top       TXN_1961373  Juice        5            3.0         6.0   
freq                1   1171     2013           2429         979   

        Payment Method  Location Transaction Date  
count             7421      6735             9841  
unique               5         4              367  
top     Digital Wallet  Takeaway          UNKNOWN  
freq              2291      3022              159
````

**Duplicates:** each `Transaction ID` should appear only once.

````python
print("Duplicated rows:", df.duplicated().sum())
print("Duplicated Transaction IDs:", df["Transaction ID"].duplicated().sum())
````

**Output:**

````text
Duplicated rows: 0
Duplicated Transaction IDs: 0
````

**Value counts:** this reveals hidden problems. We skip `Transaction ID` because every value in it is unique.

````python
for col in df.columns.drop("Transaction ID"):
    print(df[col].value_counts(dropna=False).head(15))
    print("*" * 40)
````

**Output:**

````text
Item
Juice       1171
Coffee      1165
Salad       1148
Cake        1139
Sandwich    1131
Smoothie    1096
Cookie      1092
Tea         1089
UNKNOWN      344
NaN          333
ERROR        292
Name: count, dtype: int64
****************************************
Quantity
5          2013
2          1974
4          1863
3          1849
1          1822
UNKNOWN     171
ERROR       170
NaN         138
Name: count, dtype: int64
****************************************
Price Per Unit
3.0        2429
4.0        2331
2.0        1227
5.0        1204
1.0        1143
1.5        1133
ERROR       190
NaN         179
UNKNOWN     164
Name: count, dtype: int64
****************************************
Total Spent
6.0     979
12.0    939
3.0     930
4.0     923
20.0    746
15.0    734
8.0     677
10.0    524
2.0     497
9.0     479
5.0     468
16.0    444
25.0    259
7.5     237
1.0     232
Name: count, dtype: int64
****************************************
Payment Method
NaN               2579
Digital Wallet    2291
Credit Card       2273
Cash              2258
ERROR              306
UNKNOWN            293
Name: count, dtype: int64
****************************************
Location
NaN         3265
Takeaway    3022
In-store    3017
ERROR        358
UNKNOWN      338
Name: count, dtype: int64
****************************************
Transaction Date
UNKNOWN       159
NaN           159
ERROR         142
2023-06-16     40
2023-02-06     40
2023-09-21     39
2023-07-21     39
2023-07-24     39
2023-03-13     39
2023-01-05     38
2023-10-22     37
2023-06-18     37
2023-01-25     37
2023-04-30     36
2023-08-07     36
Name: count, dtype: int64
****************************************
````

### Observations
- Missing data appears in three forms: empty (`NaN`), `"UNKNOWN"` and `"ERROR"`.
- Numeric and date columns are stored as text.
- The columns are related: `Total Spent = Quantity × Price Per Unit`, and each item has a fixed price. We can use this to **recover** values instead of guessing them.

## 3. Standardize Invalid Values
`"UNKNOWN"` and `"ERROR"` carry no information, so we convert them to `NaN`. One line handles all columns.

````python
df = df.replace(["UNKNOWN", "ERROR"], np.nan)
df.isna().sum()
````

**Output:**

````text
Transaction ID         0
Item                 969
Quantity             479
Price Per Unit       533
Total Spent          502
Payment Method      3178
Location            3961
Transaction Date     460
dtype: int64
````

## 4. Fix Data Types
Calculations need numbers, and time analysis needs real dates.
`errors="coerce"` turns anything that cannot be converted into a missing value.

````python
df["Quantity"]=pd.to_numeric(df["Quantity"])
df["Price Per Unit"]=pd.to_numeric(df["Price Per Unit"])
df["Total Spent"]=pd.to_numeric(df["Total Spent"])
df["Transaction Date"] = pd.to_datetime(df["Transaction Date"], errors="coerce")
df.dtypes
````

**Output:**

````text
Transaction ID              object
Item                        object
Quantity                   float64
Price Per Unit             float64
Total Spent                float64
Payment Method              object
Location                    object
Transaction Date    datetime64[ns]
dtype: object
````

## 5. Recover Missing Prices, Quantities and Totals

### 5.1 The menu (price list)
Each item has one fixed price. We confirm this from the data itself before relying on it.

````python
df.dropna(subset=["Item", "Price Per Unit"]).groupby("Item")["Price Per Unit"].unique()
````

**Output:**

````text
Item
Cake        [3.0]
Coffee      [2.0]
Cookie      [1.0]
Juice       [3.0]
Salad       [5.0]
Sandwich    [4.0]
Smoothie    [4.0]
Tea         [1.5]
Name: Price Per Unit, dtype: object
````

````python
item_price = {
    "Coffee": 2.0,
    "Tea": 1.5,
    "Cookie": 1.0,
    "Cake": 3.0,
    "Juice": 3.0,
    "Salad": 5.0,
    "Sandwich": 4.0,
    "Smoothie": 4.0,
}
````

### 5.2 Price from the item name
If we know the item, we know its price.

````python
df["Price Per Unit"] = df["Price Per Unit"].fillna(df["Item"].map(item_price))
````

### 5.3 Price, Quantity and Total from the formula
When two of the three values are known, the third can be calculated:

| Missing value | Formula |
|---|---|
| Price Per Unit | Total Spent / Quantity |
| Quantity | Total Spent / Price Per Unit |
| Total Spent | Quantity × Price Per Unit |

````python
df["Price Per Unit"] = df["Price Per Unit"].fillna(df["Total Spent"] / df["Quantity"])
df["Quantity"] = df["Quantity"].fillna(df["Total Spent"] / df["Price Per Unit"])
df["Total Spent"] = df["Total Spent"].fillna(df["Quantity"] * df["Price Per Unit"])

df[num_cols].isna().sum()
````

**Output:**

````text
Quantity          23
Price Per Unit     6
Total Spent       23
dtype: int64
````

Rows that are still missing a value here have **two or more** of the three numbers missing, so they cannot be calculated. We keep them as `NaN` rather than inventing numbers.

## 6. Recover Missing Item Names
We can go from price back to item **only when the price belongs to a single item**.

| Price | Item(s) | Can we recover it? |
|---|---|---|
| 1.0 | Cookie | Yes |
| 1.5 | Tea | Yes |
| 2.0 | Coffee | Yes |
| 3.0 | Cake or Juice | No (ambiguous) |
| 4.0 | Sandwich or Smoothie | No (ambiguous) |
| 5.0 | Salad | Yes |

Ambiguous cases are labeled honestly as `"Unknown Item"`.

````python
unique_price_item = {1.0: "Cookie", 1.5: "Tea", 2.0: "Coffee", 5.0: "Salad"}

df["Item"] = df["Item"].fillna(df["Price Per Unit"].map(unique_price_item))
df["Item"] = df["Item"].fillna("Unknown Item")

df["Item"].value_counts()
````

**Output:**

````text
Item
Coffee          1291
Salad           1272
Cookie          1213
Tea             1207
Juice           1171
Cake            1139
Sandwich        1131
Smoothie        1096
Unknown Item     480
Name: count, dtype: int64
````

## 7. Handle Categorical Columns
`Payment Method` and `Location` have many missing values and nothing to calculate them from.
Dropping those rows would lose a lot of sales data, and filling with the most common value would distort the results.
So we give them their own category: `"Unknown"`.

````python
for col in ["Payment Method", "Location"]:
    df[col] = df[col].fillna("Unknown")
    print(df[col].value_counts(), "\n")
    print("*" * 40)
````

**Output:**

````text
Payment Method
Unknown           3178
Digital Wallet    2291
Credit Card       2273
Cash              2258
Name: count, dtype: int64 

****************************************
Location
Unknown     3961
Takeaway    3022
In-store    3017
Name: count, dtype: int64 

****************************************
````

## 8. Handle Dates
Missing dates cannot be recovered. Forward fill or backward fill is avoided because each transaction is an independent event.

- Missing dates stay as `NaT`.
- `Date Missing` flags these rows, so they can be excluded from time-based analysis only.
- `Month` and `Day Name` are new columns that make time analysis easier.

````python
df["Date Missing"] = df["Transaction Date"].isna()
df["Month"] = df["Transaction Date"].dt.month
df["Day Name"] = df["Transaction Date"].dt.day_name()

df[["Transaction Date", "Date Missing", "Month", "Day Name"]].head(10)
````

**Output:**

````text
  Transaction Date  Date Missing  Month   Day Name
0       2023-09-08         False    9.0     Friday
1       2023-05-16         False    5.0    Tuesday
2       2023-07-19         False    7.0  Wednesday
3       2023-04-27         False    4.0   Thursday
4       2023-06-11         False    6.0     Sunday
5       2023-03-31         False    3.0     Friday
6       2023-10-06         False   10.0     Friday
7       2023-10-28         False   10.0   Saturday
8       2023-07-28         False    7.0     Friday
9       2023-12-31         False   12.0     Sunday
````

## 9. Validate the Results
### 9.1 Missing values: before vs after
"Before" counts empty, `UNKNOWN` and `ERROR` values together.

````python
before = raw.replace(["UNKNOWN", "ERROR"], np.nan).isna().sum()
after = df[raw.columns].isna().sum()
# Item gaps that could not be recovered are labeled, not empty
after["Item"] = (df["Item"] == "Unknown Item").sum()
for col in ["Payment Method", "Location"]:
    after[col] = (df[col] == "Unknown").sum()

pd.DataFrame({"Missing before": before, "Missing / Unknown after": after, "Recovered": before - after})
````

**Output:**

````text
                  Missing before  Missing / Unknown after  Recovered
Transaction ID                 0                        0          0
Item                         969                        0        969
Quantity                     479                       23        456
Price Per Unit               533                        6        527
Total Spent                  502                       23        479
Payment Method              3178                     3178          0
Location                    3961                     3961          0
Transaction Date             460                      460          0
````

Quantity is a count, so we store it as an integer. `Int64` (capital I) allows missing values.

````python
df["Quantity"] = df["Quantity"].round().astype("Int64")
df.info()
````

**Output:**

````text
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 10000 entries, 0 to 9999
Data columns (total 11 columns):
 #   Column            Non-Null Count  Dtype         
---  ------            --------------  -----         
 0   Transaction ID    10000 non-null  object        
 1   Item              9031 non-null   object        
 2   Quantity          9977 non-null   Int64         
 3   Price Per Unit    9994 non-null   float64       
 4   Total Spent       9977 non-null   float64       
 5   Payment Method    10000 non-null  object        
 6   Location          10000 non-null  object        
 7   Transaction Date  9540 non-null   datetime64[ns]
 8   Date Missing      10000 non-null  bool          
 9   Month             9540 non-null   float64       
 10  Day Name          9540 non-null   object        
dtypes: Int64(1), bool(1), datetime64[ns](1), float64(3), object(5)
memory usage: 800.9+ KB
````

## 10. Save the Clean Data

````python
df.to_csv("clean_cafe.csv", index=False)
````

## 11. Questions for Visualization (matplotlib)

| # | Question | Suggested chart |
|---|---|---|
| 1 | Which items are sold the most (total quantity)? | Bar chart |
| 2 | Which items generate the most revenue? | Horizontal bar chart |
| 3 | How does total revenue change from month to month? | Line chart |
| 4 | Which day of the week has the most transactions? | Bar chart (Monday to Sunday) |
| 5 | What is the share of each payment method? | Pie chart |
| 6 | How does revenue compare between In-store and Takeaway? | Bar chart |

#### Which items are sold the most (total quantity)?

````python
df.columns
````

**Output:**

````text
Index(['Transaction ID', 'Item', 'Quantity', 'Price Per Unit', 'Total Spent',
       'Payment Method', 'Location', 'Transaction Date', 'Date Missing',
       'Month', 'Day Name'],
      dtype='object')
````

````python
items_sold = df.groupby("Item")["Quantity"].sum().sort_values(ascending=False)

display(items_sold)
````

**Output:**

````text
Item
Coffee      3536
Juice       3505
Salad       3469
Cake        3468
Sandwich    3429
Smoothie    3336
Tea         3307
Cookie      3232
Name: Quantity, dtype: Int64
````

````python
plt.bar(items_sold.index, items_sold.values)

plt.title("Items sold")
plt.xlabel("Item")
plt.ylabel("Quantity")

plt.tight_layout()
plt.show()
````

**Output:**

![Chart 1](chart1.png)

#### Which items generate the most revenue?

````python
df.columns
````

**Output:**

````text
Index(['Transaction ID', 'Item', 'Quantity', 'Price Per Unit', 'Total Spent',
       'Payment Method', 'Location', 'Transaction Date', 'Date Missing',
       'Month', 'Day Name'],
      dtype='object')
````

````python
item_revenue = df.groupby("Item")['Total Spent'].sum().sort_values(ascending=True)

display(item_revenue)
````

**Output:**

````text
Item
Cookie       3232.0
Tea          4960.5
Coffee       7072.0
Cake        10404.0
Juice       10515.0
Smoothie    13344.0
Sandwich    13716.0
Salad       17345.0
Name: Total Spent, dtype: float64
````

````python
plt.barh(item_revenue.index,item_revenue.values)

plt.title("Item revenue")
plt.xlabel("Revenue")
plt.ylabel("Item")

plt.tight_layout()
plt.show()
````

**Output:**

![Chart 2](chart2.png)

#### How does total revenue change from month to month?

````python
Month = df["Month"].sort_values(ascending=False)
change_revenue = df.groupby(Month)["Total Spent"].sum()
display(change_revenue)
````

**Output:**

````text
Month
1.0     7254.0
2.0     6644.0
3.0     7216.0
4.0     7179.0
5.0     6957.5
6.0     7353.0
7.0     6877.5
8.0     7112.5
9.0     6871.0
10.0    7314.0
11.0    6967.0
12.0    7177.0
Name: Total Spent, dtype: float64
````

````python
plt.plot(change_revenue.index,change_revenue.values)

plt.title("Change revenue")
plt.xlabel("Month")
plt.ylabel("Revenue")

plt.tight_layout()
plt.show()
````

**Output:**

![Chart 3](chart3.png)

#### Which day of the week has the most transactions?

````python
df.columns
````

**Output:**

````text
Index(['Transaction ID', 'Item', 'Quantity', 'Price Per Unit', 'Total Spent',
       'Payment Method', 'Location', 'Transaction Date', 'Date Missing',
       'Month', 'Day Name'],
      dtype='object')
````

````python
DayName = df["Day Name"].sort_values(ascending=False)
day_transactions = df.groupby(DayName)["Transaction ID"].count()

display(day_transactions)
````

**Output:**

````text
Day Name
Friday       1388
Monday       1382
Saturday     1358
Sunday       1380
Thursday     1380
Tuesday      1311
Wednesday    1341
Name: Transaction ID, dtype: int64
````

````python
plt.bar(day_transactions.index,day_transactions.values)

plt.title("Day transactions")
plt.xlabel("Day")
plt.ylabel("Transactions")

plt.tight_layout()
plt.show()
````

**Output:**

![Chart 4](chart4.png)

#### What is the share of each payment method?

````python
payment_method_share = df["Payment Method"].value_counts()
payment_method_share
````

**Output:**

````text
Payment Method
Unknown           3178
Digital Wallet    2291
Credit Card       2273
Cash              2258
Name: count, dtype: int64
````

````python
plt.pie(
    payment_method_share.values,
    labels=payment_method_share.index,
    autopct="%1.1f%%",
    explode=[0.2,0,0,0]
)

plt.title("Payment method share")

plt.tight_layout()
plt.show()
````

**Output:**

![Chart 5](chart5.png)

#### How does revenue compare between In-store and Takeaway?

````python
df[df['Location'].isin(['In-store','Takeaway'])]
````

**Output:**

````text
     Transaction ID      Item  Quantity  Price Per Unit  Total Spent  \
0       TXN_1961373    Coffee         2             2.0          4.0   
1       TXN_4977031      Cake         4             3.0         12.0   
2       TXN_4271903    Cookie         4             1.0          4.0   
4       TXN_3160411    Coffee         2             2.0          4.0   
6       TXN_4433211       NaN         3             3.0          9.0   
...             ...       ...       ...             ...          ...   
9984    TXN_3142496  Smoothie         1             4.0          4.0   
9986    TXN_2858441  Sandwich         2             4.0          8.0   
9991    TXN_3897619  Sandwich         3             4.0         12.0   
9992    TXN_2739140  Smoothie         4             4.0         16.0   
9999    TXN_6170729  Sandwich         3             4.0         12.0   

      Payment Method  Location Transaction Date  Date Missing  Month  \
0        Credit Card  Takeaway       2023-09-08         False    9.0   
1               Cash  In-store       2023-05-16         False    5.0   
2        Credit Card  In-store       2023-07-19         False    7.0   
4     Digital Wallet  In-store       2023-06-11         False    6.0   
6            Unknown  Takeaway       2023-10-06         False   10.0   
...              ...       ...              ...           ...    ...   
9984            Cash  Takeaway       2023-07-27         False    7.0   
9986     Credit Card  In-store       2023-12-14         False   12.0   
9991            Cash  Takeaway       2023-02-24         False    2.0   
9992         Unknown  In-store       2023-07-05         False    7.0   
9999            Cash  In-store       2023-11-07         False   11.0   

       Day Name  
0        Friday  
1       Tuesday  
2     Wednesday  
4        Sunday  
6        Friday  
...         ...  
9984   Thursday  
9986   Thursday  
9991     Friday  
9992  Wednesday  
9999    Tuesday  

[6039 rows x 11 columns]
````

````python
Revenue_vs_location = df.groupby('Location')["Total Spent"].sum().sort_values(ascending=False).drop('Unknown')
Revenue_vs_location
````

**Output:**

````text
Location
In-store    27174.0
Takeaway    26552.5
Name: Total Spent, dtype: float64
````

````python
Revenue_vs_location.plot(kind='bar')

plt.title("Revenue vs location")
plt.xlabel("Location")
plt.ylabel("Revenue")
plt.xticks(rotation=30)

plt.tight_layout()
plt.show()
````

**Output:**

![Chart 6](chart6.png)
