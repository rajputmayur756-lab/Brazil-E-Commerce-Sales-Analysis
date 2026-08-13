#Brazil E-Commerce Sales Analysis

A comprehensive data analysis project of the **Brazilian E-Commerce Public Dataset by Olist**, featuring in-depth exploratory data analysis, data visualization, and actionable business insights.

## 📊 Project Overview

This project analyzes real-world e-commerce transaction data from Brazil, exploring customer behavior, sales trends, product performance, and regional patterns. The analysis uncovers key business insights to support data-driven decision-making for e-commerce operations and strategy.

### Key Features

- **Multi-dimensional Analysis**: Customers, Orders, Products, Payments, Reviews, and Geographic Data
- **Interactive Visualizations**: Leveraging Plotly and Seaborn for compelling data stories
- **Data Integration**: Connected datasets from multiple sources for holistic insights
- **Jupyter Notebook**: Complete analysis pipeline in an interactive notebook format
- **Business Insights**: Actionable findings on sales, customer satisfaction, and regional performance

## 📁 Project Structure

```
Ecommerce-Sales-Analysis/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── data/
│   └── raw/                          # Raw datasets
│       ├── olist_orders_dataset.csv
│       ├── olist_customers_dataset.csv
│       ├── olist_order_items_dataset.csv
│       ├── olist_order_payments_dataset.csv
│       ├── olist_order_reviews_dataset.csv
│       ├── olist_products_dataset.csv
│       ├── olist_sellers_dataset.csv
│       ├── olist_geolocation_dataset.csv
│       ├── product_category_name_translation.csv
│       └── archive.zip               # Compressed data files
├── nootbook/
│   └── analysis.ipynb/
│       └── analysis.ipynb           # Main analysis notebook
├── dashboard/                        # Dashboard scripts/outputs
├── report/                           # Generated reports
├── images/                           # Visualizations and screenshots
├── src/                              # Source code modules
└── .vscode/                          # VS Code configuration

```

## 📚 Dataset Description

The project uses the **Brazilian E-Commerce Public Dataset (Olist)** with the following tables:

### Core Datasets

1. **olist_orders_dataset.csv** (~17.7 MB)
   - Order IDs, customer IDs, order status
   - Purchase, approval, and delivery timestamps
   - Estimated vs actual delivery dates

2. **olist_customers_dataset.csv** (~9.0 MB)
   - Customer IDs and ZIP codes
   - Customer geographic location
   - Customer state and city information

3. **olist_order_items_dataset.csv** (~15.4 MB)
   - Order composition (products per order)
   - Order item prices and shipping costs
   - Product IDs and seller information

4. **olist_order_payments_dataset.csv** (~5.8 MB)
   - Payment methods (credit card, debit card, etc.)
   - Payment values and installments
   - Payment sequential information

5. **olist_order_reviews_dataset.csv** (~14.5 MB)
   - Customer review scores (1-5 stars)
   - Review comments and creation dates
   - Review timestamps

6. **olist_products_dataset.csv** (~2.4 MB)
   - Product IDs and categories
   - Product names and descriptions
   - Product weight and dimensions

7. **olist_sellers_dataset.csv** (~174 KB)
   - Seller IDs and geographic location
   - Seller ZIP codes, cities, and states

8. **olist_geolocation_dataset.csv** (~61.3 MB)
   - ZIP code boundaries and geographic coordinates
   - Latitude and longitude information
   - State and city location data

9. **product_category_name_translation.csv** (~2.6 KB)
   - Product category names in Portuguese
   - English translations for categories

## 🛠️ Technologies & Libraries

### Core Libraries

```
pandas              # Data manipulation and analysis
numpy              # Numerical computing
matplotlib         # Static data visualization
seaborn            # Statistical data visualization
plotly             # Interactive data visualization
```

### Python Version
- Python 3.7+

### Additional Tools
- Jupyter Notebook
- VS Code

## 📋 Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Steps

1. **Clone/Download the Repository**
   ```bash
   cd Ecommerce-Sales-Analysis
   ```

2. **Create a Virtual Environment** (Optional but recommended)
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Verify Installation**
   ```bash
   python -c "import pandas, numpy, matplotlib, seaborn, plotly; print('All packages installed successfully!')"
   ```

## 🚀 Usage

### Running the Analysis

1. **Start Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

2. **Open the Analysis Notebook**
   - Navigate to `nootbook/analysis.ipynb/analysis.ipynb`
   - Run cells sequentially to execute the analysis

3. **View Outputs**
   - Visualizations will be displayed inline
   - Check the `images/` directory for saved charts
   - Review the `report/` directory for generated reports

### Key Analysis Sections

The notebook includes analysis on:

- **Sales Performance**: Revenue trends, order volume, and growth patterns
- **Customer Analysis**: Customer segmentation, retention, and lifetime value
- **Product Insights**: Best-performing categories, product popularity
- **Payment Patterns**: Payment method preferences, installment usage
- **Customer Satisfaction**: Review scores, feedback analysis, sentiment trends
- **Geographic Analysis**: Regional performance, top cities and states
- **Delivery Performance**: On-time delivery rates, fulfillment efficiency
- **Seller Performance**: Top sellers, seller ratings, seller success factors

## 📊 Key Insights & Findings

### Sample Analysis Areas (Expected)

- **Revenue Distribution**: Understanding which product categories drive the most revenue
- **Customer Patterns**: Geographic concentration of customers and their ordering habits
- **Quality Metrics**: Customer satisfaction across regions and product categories
- **Operational Efficiency**: Delivery time performance and payment patterns
- **Growth Trends**: Year-over-year comparisons and seasonal patterns
- **Market Opportunities**: Underperforming regions and categories with growth potential

## 📈 Visualizations

The project generates various interactive and static visualizations including:

- **Pie Charts**: Market share by category and payment method
- **Bar Charts**: Top-performing sellers, products, and categories
- **Line Plots**: Sales trends over time
- **Heat Maps**: Geographic performance and correlation matrices
- **Scatter Plots**: Customer value analysis and relationship patterns
- **Box Plots**: Distribution analysis across categories
- **Geographic Maps**: Regional sales and customer distribution

## 🔍 Data Exploration Tips

### For New Users

1. Start with the Jupyter notebook (`nootbook/analysis.ipynb/analysis.ipynb`)
2. Follow the sequential analysis flow
3. Run each cell to understand the data step-by-step
4. Modify code cells to explore different dimensions
5. Export visualizations for presentations

### For Advanced Users

- Extend the analysis with machine learning models (clustering, prediction)
- Create custom dashboards using Plotly or Streamlit
- Perform time-series forecasting for sales predictions
- Implement RFM (Recency, Frequency, Monetary) segmentation
- Build recommendation systems for products

## 📁 Project Structure Details

### `/data/raw/`
Contains all raw CSV datasets from the Olist dataset. These files form the foundation of all analysis.

### `/nootbook/`
Contains the `analysis.ipynb` Jupyter notebook with the complete analysis pipeline, including:
- Data loading and exploration
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Visualization generation
- Insights and conclusions

### `/dashboard/`
Reserved for interactive dashboard scripts and outputs (can be extended with Streamlit or Dash frameworks).

### `/report/`
Generated reports, summary documents, and exported analysis results.

### `/images/`
Saved visualizations, charts, and screenshots used for presentations and documentation.

### `/src/`
Source code modules for:
- Data preprocessing functions
- Analysis utilities
- Visualization helpers
- Custom analysis functions

### `/.vscode/`
VS Code configuration for consistent development environment setup.

## 🔗 Data Relationships

```
Orders (Order ID)
├── Customers (Customer ID)
├── Order Items (Order ID) → Products (Product ID) → Sellers (Seller ID)
├── Order Payments (Order ID)
└── Order Reviews (Order ID)

Customers (Customer ZIP) → Geolocation (ZIP Code)
Sellers (Seller ZIP) → Geolocation (ZIP Code)

Products (Product Category) → Category Translation
```

## 🎯 Potential Next Steps

1. **Predictive Analytics**
   - Customer churn prediction
   - Sales forecasting
   - Delivery time estimation

2. **Advanced Segmentation**
   - RFM analysis
   - Customer lifetime value (CLV)
   - Cohort analysis

3. **Interactive Dashboards**
   - Streamlit dashboard
   - Plotly Dash application
   - PowerBI integration

4. **Machine Learning**
   - Product recommendation system
   - Sentiment analysis on reviews
   - Price optimization

5. **A/B Testing**
   - Campaign effectiveness analysis
   - Marketing channel performance

## 📝 Notes

- **Data Privacy**: This is a public dataset, but contains anonymized customer and business information
- **Time Period**: The dataset covers transactions from 2016-2018 in Brazil
- **Data Quality**: Some missing values may exist in certain fields; handled during analysis
- **Encoding**: Portuguese product categories with English translations included
- **Geographic Data**: Large geolocation file (~61 MB) used for spatial analysis

## 🤝 Contributing

To contribute to this analysis:

1. Create a new branch for your analysis
2. Add your notebooks or scripts to the appropriate directory
3. Document your findings and methodology
4. Include relevant visualizations
5. Update this README if adding new analysis areas

## 📄 License

This project uses the **Brazilian E-Commerce Public Dataset by Olist**, which is publicly available. Please refer to the [Olist Dataset](https://www.kaggle.com/olistbr/brazilian-ecommerce) page for dataset-specific terms and conditions.

## 🙏 Acknowledgments

- **Dataset Source**: [Olist Brazilian E-Commerce Dataset on Kaggle](https://www.kaggle.com/olistbr/brazilian-ecommerce)
- **Data Owner**: Olist
- **Analysis Tools**: Pandas, NumPy, Matplotlib, Seaborn, Plotly communities

## 📞 Contact & Support

For questions or suggestions regarding this analysis, please refer to the project documentation or create an issue in the repository.

---

**Last Updated**: August 2026
**Project Status**: Active Analysis
**Current Focus**: Exploratory Data Analysis & Business Intelligence
