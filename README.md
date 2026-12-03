# Stock Market Data Engineering Pipeline

An end-to-end data engineering project built with **Python, SQL, SQLite, and GitHub Actions** to extract, clean, validate, store, and analyze historical stock market data.

The pipeline retrieves daily stock market data from Yahoo Finance for five major technology companies, transforms the raw data, loads it into a relational database, and generates analytical CSV reports.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey)
![Tests](https://img.shields.io/badge/Tests-11%20passing-brightgreen)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-blue)

---

## 1. Project Overview

This project demonstrates the development of an automated ETL (Extract, Transform, Load) pipeline using real-world financial market data.

The pipeline collects historical daily stock prices for:

- Apple (AAPL)
- Microsoft (MSFT)
- Alphabet (GOOGL)
- Amazon (AMZN)
- NVIDIA (NVDA)

It processes approximately one year of historical market data and stores the cleaned records in a SQLite database.

The project also includes SQL-based analytics, automated CSV report generation, unit testing, and continuous integration using GitHub Actions.

## 2. Business Objective

Financial market data is useful for understanding stock performance, identifying trends, and comparing companies.

However, raw financial data often requires cleaning, validation, transformation, and structured storage before it can be analyzed reliably.

The objective of this project is to build a repeatable data pipeline that:

- Automates historical stock data extraction.
- Ensures data quality through validation and cleaning.
- Stores structured financial data in a relational database.
- Performs analytical queries using SQL.
- Generates reusable reports in CSV format.
- Validates pipeline components through automated testing.
- Automates testing and pipeline execution using GitHub Actions.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.12 | Pipeline development |
| yfinance | Stock market data extraction |
| Pandas | Data manipulation and transformation |
| SQLite | Relational database storage |
| SQL | Data analysis and reporting |
| Pytest | Automated testing |
| Git | Version control |
| GitHub | Source code hosting |
| GitHub Actions | Continuous integration and scheduled automation |

## 4. Pipeline Architecture

The project follows a traditional ETL architecture.

```text
              Yahoo Finance
                    |
                    v
             DATA EXTRACTION
               (extract.py)
                    |
                    v
            DATA TRANSFORMATION
              (transform.py)
                    |
                    v
              DATA VALIDATION
                    |
                    v
              SQLITE DATABASE
              (database.py)
                    |
                    v
               SQL ANALYTICS
             (analytics.sql)
                    |
                    v
             CSV REPORT GENERATION
               (report.py)
                    |
                    v
              REPORTS DIRECTORY
```

### ETL Process

**1. Extract**

- Retrieve historical daily stock market data using Yahoo Finance.
- Collect approximately one year of data for five stock tickers.
- Handle extraction errors using logging and retry mechanisms.

**2. Transform**

- Select required columns.
- Standardize date formats.
- Remove duplicate ticker/date records.
- Convert numeric columns to appropriate data types.
- Remove invalid and missing records.
- Validate prices and trading volumes.
- Check OHLC price consistency.
- Calculate daily adjusted closing price returns.

**3. Load**

- Create SQLite database tables.
- Store cleaned stock market records.
- Enforce uniqueness using ticker and date.
- Use UPSERT operations to update existing records without creating duplicates.

**4. Analyze**

- Execute analytical SQL queries.
- Generate CSV reports from query results.
- Validate database records through SQL checks.

## 5. Project Structure

```text
stock-market-data-pipeline/
│
├── .github/
│   └── workflows/
│       ├── tests.yml
│       └── pipeline.yml
│
├── data/
│
├── reports/
│   ├── latest_stock_prices.csv
│   ├── total_stock_returns.csv
│   ├── daily_return_statistics.csv
│   ├── top_trading_volumes.csv
│   ├── duplicate_check.csv
│   └── moving_average_7d.csv
│
├── sql/
│   ├── schema.sql
│   └── analytics.sql
│
├── src/
│   ├── __init__.py
│   ├── extract.py
│   ├── transform.py
│   ├── database.py
│   ├── pipeline.py
│   └── report.py
│
├── tests/
│   ├── __init__.py
│   ├── test_transform.py
│   └── test_database.py
│
├── .gitignore
├── main.py
├── requirements.txt
└── README.md
```

## 6. Database Design

The project uses SQLite to store structured stock market data.

### Table: stock_prices

| Column | Description |
|---|---|
| id | Primary key |
| ticker | Stock ticker symbol |
| date | Trading date |
| open | Opening price |
| high | Highest price |
| low | Lowest price |
| close | Closing price |
| adj_close | Adjusted closing price |
| volume | Trading volume |
| daily_return_pct | Daily percentage return |
| created_at | Record creation timestamp |

A unique constraint on `(ticker, date)` prevents duplicate records.

Indexes are created on ticker, date, and the combined ticker/date fields to support analytical queries.

## 7. SQL Analytics

The project includes six analytical SQL queries.

| Analysis | Description |
|---|---|
| Latest Stock Prices | Retrieves the most recent available price for each ticker |
| Total Stock Returns | Calculates overall adjusted closing price returns |
| Daily Return Statistics | Calculates average, minimum, and maximum daily returns |
| Top Trading Volumes | Identifies the ten highest trading-volume records |
| Duplicate Check | Identifies duplicate ticker/date combinations |
| 7-Day Moving Average | Calculates rolling seven-day adjusted closing price averages |

SQL concepts demonstrated:

- Common Table Expressions (CTEs)
- Window functions
- `ROW_NUMBER()`
- `PARTITION BY`
- Aggregate functions
- `GROUP BY`
- `ORDER BY`
- Rolling averages

## 8. Generated Reports

The pipeline automatically generates six CSV reports inside the `reports/` directory.

These reports can be downloaded, explored, and used for further analysis or visualization.

## 9. Installation and Setup

### Prerequisites

- Python 3.11 or newer
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the repository

```bash
git clone https://github.com/ChristineIsmail/stock-market-data-pipeline.git
```

### Step 2: Navigate to the project directory

```bash
cd stock-market-data-pipeline
```

### Step 3: Create a virtual environment

```bash
python -m venv venv
```

### Step 4: Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

## 10. Running the Pipeline

Run the complete ETL pipeline using:

```bash
python main.py
```

The pipeline automatically:

1. Extracts stock market data.
2. Transforms and validates the data.
3. Creates the SQLite database tables.
4. Loads the cleaned records.
5. Validates database record counts.
6. Executes SQL analytics.
7. Generates six CSV reports.

The pipeline displays a summary of its execution.

## 11. Automated Testing

The project uses Pytest to validate the transformation and database components.

Run all tests:

```bash
pytest -v
```

### Test Coverage

**Transformation tests:**
- Duplicate removal.
- Daily return calculation.
- Missing required columns.
- Invalid price handling.
- Date sorting.
- Missing value handling.

**Database tests:**
- Database connection.
- Table creation.
- Data loading.
- UPSERT duplicate prevention.
- Empty dataset validation.

The project currently contains **11 automated tests**, which have passed successfully.

## 12. GitHub Actions Automation

The project uses two GitHub Actions workflows.

### Python Tests (`tests.yml`)

Automatically executes the test suite when:

- Code is pushed to the `main` branch.
- A pull request targets the `main` branch.

### Stock Market ETL Pipeline (`pipeline.yml`)

Supports:

- Manual execution through GitHub Actions.
- Scheduled execution every weekday at 18:00 UTC.
- Automatic installation of Python dependencies.
- Execution of the complete ETL pipeline.
- Uploading generated CSV reports as downloadable workflow artifacts.

## 13. Project Results

During local execution, the pipeline successfully processed:

| Metric | Result |
|---|---:|
| Stock tickers | 5 |
| Records extracted | 1,255 |
| Records transformed | 1,255 |
| Database records | 1,255 |
| CSV reports generated | 6 |
| Automated tests passed | 11 |

The duplicate validation query returned no duplicate records.

The pipeline also supports repeatable execution through UPSERT operations.


## 14. Future Improvements

Potential extensions include:

- Building an interactive stock market dashboard using Streamlit.
- Adding more financial indicators and technical analysis.
- Implementing data visualization with Matplotlib or Plotly.
- Adding historical data monitoring and anomaly detection.
- Integrating a cloud database.
- Adding data quality monitoring and pipeline execution metrics.

## 15. Author

**Christine Ismail**

Aspiring Data Engineer interested in Python, SQL, data pipelines, database management, and automated data workflows.

**GitHub Repository:**  
https://github.com/ChristineIsmail/stock-market-data-pipeline

---

*This project was developed as a hands-on data engineering portfolio project using publicly accessible financial market data.*