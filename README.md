# Python-Projects-and-Dashboard
#  Data Science & Analytics Portfolio: Stock Market Analysis & Tech Trends Dashboard

This repository contains two end-to-end data analytics projects built as part of the IBM Data Science / Data Analytics curriculum:
1. **Extracting and Visualizing Stock Data (Python):** Automated extraction of historical stock prices and quarterly revenue data for **Tesla (`TSLA`)** and **GameStop (`GME`)**, followed by interactive dual-axis visualizations.
2. **Developer Technology & Demographics Dashboard (IBM Cognos Analytics):** Interactive business intelligence dashboards analyzing current developer tech stacks, future technology adoption trends, and global respondent demographics.


##  Project 1: Extracting and Visualizing Stock Data (`TSLA` & `GME`)

### Overview
In financial analysis, comparing a company's share price against its underlying revenue helps reveal market sentiment vs. fundamental performance. This Jupyter Notebook automates data collection from financial APIs and web pages, cleans the datasets, and renders interactive Plotly dashboards.

### Key Steps & Methodology
* **Stock Data Extraction (`yfinance`):** Pulled maximum historical trading data (`Open`, `High`, `Low`, `Close`, `Volume`, `Dividends`, `Stock Splits`) for **Tesla (`TSLA`)** and **GameStop (`GME`)**.
* **Web Scraping (`requests` & `BeautifulSoup`):** Parsed HTML tables from Macrotrends archived datasets to extract historical quarterly revenue for both companies.
* **Data Cleaning (`pandas`):** Removed currency symbols (`$`), commas, null values, and empty strings to convert revenue figures into numeric formats.
* **Interactive Visualization (`plotly`):** Built a reusable `make_graph()` function generating stacked subplots comparing **Historical Share Price ($US)** and **Historical Revenue ($US Millions)** up to June 2021.

### Tech Stack
* **Language:** Python 3.12
* **Libraries:** `yfinance`, `pandas`, `requests`, `beautifulsoup4` (`bs4`), `plotly`, `nbformat`

---

## 📈 Project 2: Technology Usage & Demographics Dashboard

### Overview
A three-page interactive dashboard built in **IBM Cognos Analytics** exploring software developer survey data across current usage, future adoption goals, and demographic breakdowns.

### Dashboard Highlights
1. **Page 1 — Current Technology Usage:**
   * **Top Programming Languages:** JavaScript (14,943), SQL (12,602), HTML/CSS (12,410), TypeScript (10,709), and Python (9,590).
   * **Top Databases:** PostgreSQL, MySQL, SQLite, MongoDB, and Microsoft SQL Server.
   * **Top Cloud Platforms & Web Frameworks:** Dominated by Amazon Web Services (AWS), Microsoft Azure, and Google Cloud, alongside Node.js and React.
2. **Page 2 — Future Technology Trends:**
   * Highlights strong developer interest in **Python, JavaScript, TypeScript, SQL, Go, and Rust**, as well as **PostgreSQL**, **AWS/Azure/Google Cloud**, and **React/Node.js**.
3. **Page 3 — Respondent Demographics:**
   * **Age Distribution:** Largest cohorts in the **25–34** (7,788) and **35–44** (5,149) age brackets, followed by **18–24** (2,988) and **45–54** (2,053).
   * **Education Level:** Majority hold a **Bachelor's Degree** (8,629) or **Master's Degree** (5,000), followed by Some College/University Study (2,456).
   * **Geographic Reach:** Global respondent distribution mapped across North America, Europe, Asia, Africa, and South America.

### Tools Used
* **BI Platform:** IBM Cognos Analytics (Bar charts, column charts, word clouds, treemaps, packed bubble charts, line charts, and geospatial maps).

---

## 🚀 How to Run the Python Notebook Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the required dependencies:**
   ```bash
   pip install yfinance pandas requests beautifulsoup4 plotly nbformat
   ```

3. **Launch Jupyter Notebook or JupyterLab:**
   ```bash
   jupyter notebook
   ```
   Open the `.ipynb` file and run all cells sequentially to extract the latest stock data and render the interactive Plotly charts.


