# 📈 StockSentry AI - Stock Price Prediction System

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=Streamlit&logoColor=white)](https://streamlit.io)
[![GitHub](https://img.shields.io/badge/GitHub-StockSentry--AI-181717?logo=github)](https://github.com/Navneetg2003/StockSentry-AI)

An AI-powered stock price prediction system that combines machine learning, FinBERT sentiment analysis, and real-time news integration to predict next-day stock prices with high accuracy.

> ⚠️ **Disclaimer**: This tool is for educational and research purposes only. Not financial advice. Always do your own research before making investment decisions.
---

## 🧠 System Architecture

The pipeline flows from raw data ingestion to a weighted prediction output:

1. **User Input:** Ticker selection via Dashboard.
2. **Data Ingestion:** Historical data fetched via `yfinance`.
3. **Feature Engineering:** Calculation of 20+ technical indicators.
4. **Model Execution:** Parallel processing through Technical ML (RF, XGBoost) and FinBERT Sentiment Analysis.
5. **Synthesis:** Weighted prediction output displayed on the Streamlit UI.

---

## ✨ Core Features

* **Dual ML Models:** High-performance forecasting using Random Forest and XGBoost.
* **FinBERT Sentiment Scoring:** Advanced NLP specifically pre-trained for financial language.
* **Rich Feature Engineering:** 20+ technical indicators (Moving Averages, RSI, MACD, etc.).
* **Global Market Support:** Real-time data for US (NYSE/NASDAQ), India (NSE/BSE), UK (LSE), and Crypto.
* **Interactive Dashboard:** Built with Streamlit for seamless data visualization.
* **Time-Series Validation:** Robust testing logic specifically for sequential financial data.

---

## 📊 Model Pipeline

The prediction engine follows a strict 7-step process:
1. **Fetch Data:** Pull 6 months of historical OHLCV data.
2. **Engineer Features:** Calculate technical indicators and oscillators.
3. **News Extraction:** Scrape/Fetch the latest relevant financial headlines.
4. **Sentiment Analysis:** Compute a polarity score using the FinBERT model.
5. **Training:** Execute model training with time-series cross-validation.
6. **Prediction:** Generate the base next-day price forecast.
7. **Adjustment:** Apply a sentiment-weighted modifier (weighted at 15% of final output).

---

## 🛠 Tech Stack

| Category | Tools |
| :--- | :--- |
| **Frontend** | Streamlit |
| **Machine Learning** | scikit-learn, XGBoost, HuggingFace (FinBERT) |
| **Data Processing** | Pandas, NumPy, yfinance |
| **Visualization** | Plotly, Matplotlib |

---
## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Internet connection (for fetching stock data and news)

## 🚀 Quick Start - Step by Step

### Step 1: Clone the Repository
```bash
# Clone from GitHub
git clone https://github.com/Navneetg2003/StockSentry-AI.git
cd StockSentry-AI

# OR download ZIP and extract
cd "f:\StockSentry-AI"
```

### Step 2: Create Virtual Environment
```powershell
# Windows PowerShell (RECOMMENDED)
python -m venv venv

# Activate the virtual environment
.\venv\Scripts\Activate.ps1

# If you get an execution policy error, run this first:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Alternative for Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install All Dependencies
```powershell
# Make sure you see (venv) at the start of your terminal prompt
pip install -r requirements.txt

# This will install (~500MB total):
# ✓ streamlit - Web interface
# ✓ yfinance - Stock market data
# ✓ scikit-learn, xgboost - ML models
# ✓ transformers, torch - FinBERT AI (~400MB)
# ✓ gspread - Google Sheets integration
# ✓ plotly, matplotlib - Charts
```

**Wait for installation to complete** (may take 3-5 minutes)

### Step 4: Verify Installation
```powershell
# Check if packages installed correctly
pip list | Select-String "streamlit|yfinance|transformers"

# You should see version numbers for all three packages
```

### Step 5: Run the Application
```powershell
# Start the Streamlit web app
streamlit run app.py

# The terminal will show:
# Local URL: http://localhost:8501
# Network URL: http://192.168.x.x:8501
```

**Your browser will automatically open** to http://localhost:8501

## 🔄 Running Again (After First Setup)

Every time you want to use the app:

```powershell
# 1. Open PowerShell and navigate to project folder
cd "f:\StockSentry-AI"

# 2. Activate virtual environment
.\venv\Scripts\Activate.ps1

# 3. Run the app
streamlit run app.py

# 4. Open browser to http://localhost:8501
```

## ⏹️ Stopping the Application

```powershell
# In the terminal running Streamlit:
# Press Ctrl + C

# Then deactivate virtual environment:
deactivate
```

## 🎯 Access the App
Once running:
- **Local**: http://localhost:8501
- **Network**: http://<your-ip>:8501 (for other devices on same network)

## 💻 Usage

### Web Interface
1. Enter a company name or ticker symbol (e.g., "Apple" or "AAPL")
2. Click "Run Analysis"
3. View:
   - Current price
   - Predicted price for tomorrow
   - Expected change percentage
   - Interactive charts
   - Historical data

### Command Line
```bash
python backend.py
# Follow the prompts to enter company/ticker
```

## 📊 How It Works

1. **Ticker Resolution**: Converts company names to ticker symbols using built-in alias map and Yahoo Finance search
2. **News Fetching**: Triggers n8n webhook to fetch latest news headlines
3. **Historical Data**: Downloads 6 months of stock price data from Yahoo Finance
4. **Feature Engineering**: Creates technical indicators (moving averages, volatility, returns)
5. **Sentiment Analysis**: Runs FinBERT on news headlines to compute sentiment scores
6. **Model Training**: Trains Random Forest/XGBoost on historical data with time-series validation
7. **Prediction**: Combines ML prediction with sentiment-weighted adjustment
8. **Results**: Displays predicted next-day price with currency and change percentage


### Sample Prediction Output
```
Company: Apple Inc. (AAPL)
Current Price: $185.50
Predicted Price (Next Day): $187.25
Expected Change: +0.94% ↗️
Sentiment Score: 0.68 (Positive)
Confidence: High
```

## ⚙️ Configuration

### Environment Variables (Optional)
Create a `.env` file:
```env
# Google Sheets (if using service account)
GOOGLE_SHEET_NAME=stocksentry
GOOGLE_SHEET_ID=1sUCmw_J13onwgsHqMxPUkBaY3-TvSBRlfow7ZiuyX1A
SERVICE_ACCOUNT_FILE=credentials.json

# n8n Webhook
N8N_WEBHOOK_URL=https://navneetgupta.app.n8n.cloud/webhook/138bb9dd-f80c-4c3a-a941-f90b62870a37

# Logging
LOG_LEVEL=INFO
```

**Google Sheets Setup**:
- Sheet URL: https://docs.google.com/spreadsheets/d/1sUCmw_J13onwgsHqMxPUkBaY3-TvSBRlfow7ZiuyX1A/edit
- Required Columns: `headline`, `snippet` (lowercase)
- Must be set to public view access for CSV export OR use service account authentication

### Advanced Settings (in Streamlit UI)
- Google Sheet Name
- n8n Webhook URL
- Service Account Path

## 🗂️ Project Structure

```
.
├── app.py                  # Streamlit web interface
├── backend.py              # Core ML and sentiment logic
├── requirements.txt        # Python dependencies
├── test_webhook.py         # Webhook testing utility
├── .gitignore             # Git ignore rules
├── README.md              # This file
└── .venv/                 # Virtual environment (created)
```

## 📦 Dependencies

Key packages:
- `streamlit` - Web interface
- `pandas`, `numpy` - Data manipulation
- `yfinance` - Stock data
- `scikit-learn`, `xgboost` - Machine learning
- `transformers`, `torch` - FinBERT sentiment analysis
- `plotly`, `matplotlib`, `seaborn` - Visualization
- `gspread`, `oauth2client` - Google Sheets integration
- `requests` - HTTP requests

See `requirements.txt` for complete list.

## 📝 Important Notes

- **Educational Purpose**: Predictions are for educational and research purposes only - **NOT financial advice**
- **Fresh Training**: Model trains from scratch on each run (no model persistence)
- **Sentiment Impact**: News sentiment has 15% base weight in final predictions
- **Data Window**: Uses last 6 months of historical data by default
- **Real-time Analysis**: Sentiment scores computed fresh on each run (no caching)
- **Market Hours**: Predictions work 24/7, but market data updates only during trading hours
- **Accuracy**: Past performance doesn't guarantee future results

## 🚀 Future Enhancements

- [ ] Model persistence and incremental training
- [ ] Multiple timeframe predictions (1 day, 1 week, 1 month)
- [ ] Portfolio analysis and optimization
- [ ] Real-time price updates via WebSocket
- [ ] Backtesting framework
- [ ] Technical analysis indicators dashboard
- [ ] Email/SMS alerts for price targets
- [ ] API endpoint for programmatic access

## 🙏 Acknowledgments

- **FinBERT Model**: [ProsusAI/finbert](https://huggingface.co/ProsusAI/finbert) for financial sentiment analysis
- **Yahoo Finance**: Free stock market data API via [yfinance](https://github.com/ranaroussi/yfinance)
- **Streamlit**: Amazing framework for building ML web apps
- **HuggingFace**: Transformer models and NLP infrastructure
- **n8n**: Workflow automation for news integration
- **Open Source Community**: All the amazing libraries that make this possible

## 📞 Contact & Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/menerucha/StockSentry-AI/issues)
- **Developer**: [menerucha](https://github.com/menerucha)

