# Pharmaceutical Sales Data Analysis

Exploratory data analysis of pharmaceutical sales across 8 <Expansion term="ATC">Anatomical Therapeutic Chemical classification system used to categorize active drug ingredients.</Expansion> drug categories using Python, Pandas, and Matplotlib.

## Project Page URL
[https://github.com/sakshidhage23/pharma-sales-analysis]
(https://roadmap.sh/projects/pharmaceutical-sales-data)
---

## Project Objectives & Questions Answered
This project analyzes daily, weekly, monthly, and hourly pharmaceutical sales records (`salesdaily.csv`, `salesweekly.csv`, `salesmonthly.csv`, `saleshourly.csv`) to answer six key questions:
1. What are the total sales quantities for each drug category (ATC code)?
2. Which individual drug categories/codes have the highest total sales?
3. Which three drugs had the highest sales in **January 2015**, **July 2016**, and **September 2017**?
4. Which drug was sold the most often (highest number of active sales days) in **2017**?
5. Which drug category has the highest average daily sales?
6. Are respiratory drugs (**R03**) sold more during specific months (seasonality analysis)?

---

## Dataset Structure
The dataset inside the `archive/` folder tracks sales across the following 8 ATC drug categories:
- **M01AB:** Anti-inflammatory and antirheumatic products, non-steroids (Acetic acid derivatives)
- **M01AE:** Anti-inflammatory and antirheumatic products, non-steroids (Propionic acid derivatives)
- **N02BA:** Other analgesics and antipyretics (Salicylic acid and derivatives)
- **N02BE:** Other analgesics and antipyretics (Pyrazolones and Anilides)
- **N05B:** Psycholeptics drugs (Anxiolytic drugs)
- **N05C:** Psycholeptics drugs (Hypnotics and sedatives drugs)
- **R03:** Drugs for obstructive airway diseases (Respiratory drugs)
- **R06:** Antihistamines for systemic use

---

## Repository Structure
```text
pharma-sales-analysis/
├── archive/
│   ├── salesdaily.csv
│   ├── salesweekly.csv
│   ├── salesmonthly.csv
│   └── saleshourly.csv
├── analysis.ipynb          # Python script answering all 6 questions with plots
├── requirements.txt     # Required Python libraries
└── README.md            # Project documentation
