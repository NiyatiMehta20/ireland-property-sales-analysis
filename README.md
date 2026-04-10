# Ireland Property Sales Analysis

> End-to-end Irish property market analysis pipeline — scraping 1,100+ residential sales records (2022–2025), cleaning and engineering features, and performing exploratory data analysis on price trends, property types, locations, and buyer profiles.
>
> ---

## Overview

This project collects and analyses Irish residential property sales data across four years (2022–2025). It is split into two notebooks: one for data collection via web scraping, and one for data cleaning, feature engineering, and exploratory analysis.

---
## Notebook 1 — Web Scraping

- Scrapes paginated HTML property listings from `mlg.ucd.ie` for years 2022–2025
- Parses each listing using `BeautifulSoup` to extract: sale date, price, location, year built, garden, garage, property details, and first-time buyer status
- Iterates across all pages per year, stopping gracefully on 404
- Exports the full dataset to `property_sales_full.csv`

**Libraries:** `requests`, `BeautifulSoup`, `pandas`

---

## Notebook 2 — Cleaning, Feature Engineering & EDA

### Data Cleaning
- Price: strips currency symbols, removes commas, converts to numeric
- Date: handles multiple formats (`dayfirst`, ISO, `%d-%b-%y`) with fallback parsing
- Garden / Garage: normalises boolean variants (`yes/no/true/false/has garden`) to 0/1
- Year Built: coerced to numeric
- First Time Buyer: normalised to binary flag

### Feature Engineering
- Extracts **bedrooms**, **bathrooms**, **storeys**, and **property type** (Detached, Semi-Detached, Terraced, Bungalow, Duplex) from free-text `Property Details` field using regex

### Exploratory Analysis & Visualisations
- Average property price by year (bar chart)
- Distribution of sale prices (histogram)
- Price vs. number of bedrooms (scatter)
- Average price by property type (horizontal bar)
- Average price by location (horizontal bar)
- Mean price comparison: first-time buyers vs non-first-time buyers

---

## Dataset

| Column | Description |
|--------|-------------|
| `date` | Sale date |
| `price` | Raw price string (EUR) |
| `Location` | Area/neighbourhood |
| `Year Built` | Year property was constructed |
| `Garden` | Garden present (boolean) |
| `Garage` | Garage present (boolean) |
| `Property Details` | Free-text description |
| `First Time Buyer` | FTB flag |
| `year` | Scraped year (2022–2025) |

~1,127 records across 4 years.

---
