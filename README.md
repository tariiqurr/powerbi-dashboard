# 🍏 Apple Advanced Enterprise Analytics: Power BI Dashboard & 50K AI-Generated Dataset

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Dataset-Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An enterprise-grade, comprehensive Business Intelligence solution built for **Apple Inc.** data ecosystems. This repository features a rich **50,000-row AI-generated synthetic enterprise dataset** powering an advanced interactive Power BI Dashboard designed to track global hardware/software sales, customer lifetime value (LTV), retail store performance, supply chain logistics, and customer satisfaction metrics.

---

## 📊 Project Overview

This dashboard translates massive raw operational data streams into actionable executive insights. Designed with modern UI/UX principles, the report provides deep dives into Apple's core business verticals:

1. **Global Retail & E-Commerce Sales**: Revenue performance across Mac, iPhone, iPad, Apple Watch, Services (iCloud, Apple Music, App Store), and Accessories.
2. **Customer Demographics & Behavior**: Segmentation, acquisition channels, repeat purchase rates, and Net Promoter Scores (NPS).
3. **Supply Chain & Regional Fulfillment**: Regional distribution analysis across Americas, EMEA, APAC, and Greater China.
4. **Financial KPI Tracking**: Gross margins, YoY growth, average order value (AOV), and churn rates.

---

## 📁 Repository Structure

```tree
📦 PowerBI Dashboard
├── 📄 apple-powerbi-dashboard.pbix         # Fully interactive Power BI Dashboard (with pre-loaded data & models)
├── 📄 apple-powerbi-dashboard-template.pbit  # Power BI Template file (for clean schema deployment)
├── 📊 apple-synthetic-data.xlsx             # 50,000-row AI-generated synthetic enterprise dataset
├── 📄 apple-powerbi-dashboard-preview.pdf   # Visual preview export of the dashboard pages
├── 📄 .gitignore                            # Git ignore configuration
└── 📜 README.md                             # Project documentation
```

---

## 🛠️ Key Files Included

- **`apple-powerbi-dashboard.pbix`**: The primary Power BI report containing pre-built DAX measures, star schema relationships, interactive drill-throughs, custom tooltips, and executive summary pages.
- **`apple-powerbi-dashboard-template.pbit`**: A reusable template file that allows analysts to connect their own live data sources while retaining the rigorous data model and visual formatting.
- **`apple-synthetic-data.xlsx`**: A robust, high-fidelity **50,000-row dataset** featuring realistic transactional logs, customer profiles, store locations, date dimensions, and product hierarchies generated via advanced AI modeling.
- **`apple-powerbi-dashboard-preview.pdf`**: A high-resolution PDF export showcasing the layout, color palettes, and data storytelling format of the dashboard.

---

## 🚀 Getting Started & How to Use

### Prerequisites
- **Microsoft Power BI Desktop** (latest version recommended)
- **Microsoft Excel** (to inspect or query the raw dataset)

### Steps to Run Locally
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/YOUR-USERNAME/PowerBI-Dashboard.git
   cd "PowerBI Dashboard"
   ```
2. **Open the Dashboard**:
   - Double-click `apple-powerbi-dashboard.pbix` to launch the interactive report directly in Power BI Desktop.
3. **Explore the Data**:
   - Open `apple-synthetic-data.xlsx` to review the underlying 50k records and data dictionaries.

---

## 📈 Dashboard Highlights & DAX Measures
- **Time Intelligence**: `[YoY Revenue Growth]`, `[Trailing 12 Months (TTM) Sales]`, `[Quarter-to-Date (QTD) Performance]`
- **Customer Analytics**: `[Customer Lifetime Value (LTV)]`, `[Churn Prediction Rate]`, `[Repeat Purchase Frequency]`
- **Dynamic Formatting**: Currency selectors and conditional alert formatting on KPI cards.

---

## 🤝 Contributing
Contributions, enhancements, and feature requests are welcome! Feel free to fork this repository and submit a pull request.

## 📄 License
Distributed under the [MIT License](LICENSE). See `LICENSE` for more information.
