# Stock Price vs. Revenue Dashboard
### *A Data Science Case Study in Investment Analysis*

> **Role:** Data Scientist / Data Analyst — Startup Investment Firm  
> **Tools:** Python · yfinance · BeautifulSoup · Pandas · Matplotlib  
> **Stocks Analyzed:** Tesla (TSLA) · GameStop (GME)

---

## What This Project Is

This project builds an **automated stock analysis pipeline** that extracts financial data from multiple sources, cleans it, and visualises it in a two-panel dashboard — comparing historical share price against quarterly revenue for two high-profile stocks.

> The full analysis, narrative, and investment insights live inside the notebook:  
> 👉 **[`Stock_Price_Dashboard.ipynb`](./Stock_Price_Dashboard.ipynb)**

---

## Project Structure

```
stock-price-dashboard/
│
├── README.md                        ← Project overview & setup guide
├── Stock Price Dashboard.ipynb      ← Full analysis, code & storytelling
├── requirements.txt                 ← Python dependencies
├── .gitignore                       ← Files excluded from version control
└── assets/
    ├── tesla_dashboard.png          ← Tesla chart output
    └── gamestop_dashboard.png       ← GameStop chart output
```

---

## 🛠️ Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/stock-price-dashboard.git
cd stock-price-dashboard
```

### 2. Create a Virtual Environment *(Recommended)*
```bash
python3 -m venv venv
source venv/bin/activate        # Mac / Linux
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the Notebook
```bash
jupyter notebook Stock_Price_Dashboard.ipynb
```

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `yfinance` | ≥ 0.2.0 | Stock price data via Yahoo Finance API |
| `pandas` | ≥ 1.3.0 | Data cleaning and transformation |
| `matplotlib` | ≥ 3.4.0 | Dashboard visualisation |
| `requests` | ≥ 2.26.0 | HTTP requests for web scraping |
| `beautifulsoup4` | ≥ 4.10.0 | HTML parsing and revenue data extraction |
| `notebook` | ≥ 6.4.0 | Jupyter notebook environment |

---

## Author

**Sabelo Thandolwethu Mnikathi**-Junior Data Scientist  
IBM Data Science Professional Certificate · Python Project for Data Science

---

## License

This project is for educational purposes as part of the IBM Data Science Professional Certificate program.

---

## Acknowledgements

- **IBM Skills Network** Project framework and revenue data sources
- **yfinance** Yahoo Finance API wrapper for stock data
- **Reddit WallStreetBets** Inadvertently providing one of the most interesting data science case studies of 2021