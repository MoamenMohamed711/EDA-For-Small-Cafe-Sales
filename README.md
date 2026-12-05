<p align="center">
  <img src="banner.svg" alt="Cafe Sales EDA banner" width="100%">
</p>

# ☕ Cafe Sales: Data Cleaning & EDA

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-charts-11557C)

Cleaning a messy dataset of **10,000 cafe transactions** and exploring it with pandas and matplotlib.

## 📌 The Problem

The raw data has empty cells, `UNKNOWN` and `ERROR` values, and numbers and dates stored as text.

| Column | Description |
|---|---|
| `Transaction ID` | Unique ID of the transaction |
| `Item` | Product sold |
| `Quantity` | Number of units |
| `Price Per Unit` | Price of one unit |
| `Total Spent` | Quantity × Price Per Unit |
| `Payment Method` | Cash, Credit Card or Digital Wallet |
| `Location` | In-store or Takeaway |
| `Transaction Date` | Date of the transaction |

## 🧹 Cleaning Steps

1. Converted `UNKNOWN` and `ERROR` to missing values.
2. Fixed numeric and date data types.
3. Recovered prices from the item name.
4. Recovered price, quantity and total using `Total = Quantity × Price`.
5. Recovered item names only where the price belongs to a single item; the rest are `Unknown Item`.
6. Labeled missing payment methods and locations as `Unknown`.
7. Kept missing dates empty and flagged them.

## ✅ Recovery Results

| Column | Missing before | Missing or unknown after | Recovered |
|---|---:|---:|---:|
| Item | 969 | 480 | 489 |
| Quantity | 479 | 23 | 456 |
| Price Per Unit | 533 | 6 | 527 |
| Total Spent | 502 | 23 | 479 |

## 📊 Key Findings

- **Salad** generates the most revenue among known items.
- **Monthly revenue is stable**, ranging from 6,644 (February) to 7,353 (June) for transactions with a known date.
- **Days of the week are similar**: Friday has the most transactions (1,388) and Tuesday the fewest (1,311).
- **Payment methods are balanced**: about 33% each among known values. However, 31.8% of all transactions have no recorded method.
- **In-store and Takeaway are close**: 27,174 vs 26,552.5 in revenue. Location is unknown for 39.6% of transactions.

## 🚀 How to Run

1. Open `Cafe_Sales_EDA_Organized.ipynb` in Google Colab or Jupyter.
2. Provide `dirty_cafe.csv` (in Colab, upload it to `/content/`).
3. Select **Restart and run all**.

The cleaned data is saved as `clean_cafe.csv`.

## 📁 Files

```
├── README.md
├── banner.svg
└── Cafe_Sales_EDA_Organized.ipynb
```
