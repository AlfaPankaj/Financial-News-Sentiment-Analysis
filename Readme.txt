Financial News Sentiment Analysis for Stock Price Correlation

🚀 Project Overview
This project analyzes the relationship between financial news sentiment and the stock price movements of a specific company (Apple Inc. - AAPL). The data pipeline fetches daily stock prices and relevant news articles, performs sentiment analysis on the news headlines using a pre-trained FinBERT model, and then merges these two data streams to visualize potential correlations.

A key challenge discovered during this project was the limitation of free news APIs for historical data. As a result, the project was adapted to perform a rolling analysis of the last 30 days, providing real-time insight into how current news sentiment correlates with recent stock performance.

Key Features
Automated Data Collection: Scripts to fetch daily stock data from yfinance and news articles from NewsAPI.org.

Financial Sentiment Analysis: Utilizes the ProsusAI/finbert model from Hugging Face to accurately classify financial news headlines as positive, negative, or neutral.

Data Aggregation: Processes multiple daily news articles into a single, aggregated daily sentiment score.

Time-Series Merging: Intelligently combines the daily stock data with the corresponding aggregated sentiment scores.

Insightful Visualization: Generates clear, dual-axis charts to visually compare stock price trends with news sentiment.

📊 Project Architecture
The project follows a sequential data pipeline model:

[News API] [yfinance API]
      |            |
      V            V
[ Daily Data Collection (Python Scripts) ]
      |
      V
[ Raw Data Storage (JSON/CSV) ]
      |
      V
[ Sentiment Analysis (Hugging Face FinBERT) ]
      |
      V
[ Aggregate & Merge Sentiment with Stock Data (Pandas) ]
      |
      V
[ Final Processed Data (CSV) ]
      |
      V
[ Analysis & Visualization (Matplotlib / Seaborn) ]

🛠️ Tech Stack
Language: Python

Data Handling: Pandas

Data Fetching: yfinance, Requests

NLP/Sentiment Analysis: Hugging Face Transformers, PyTorch

Environment Variables: python-dotenv

Visualization: Matplotlib, Seaborn

⚙️ Setup and Installation
To run this project on your local machine, follow these steps:
1. Clone the Repository

git clone [https://github.com/your-username/financial-sentiment-analysis.git](https://github.com/your-username/financial-sentiment-analysis.git)
cd financial-sentiment-analysis

2. Create a Virtual Environment (Recommended)

# For Windows
python -m venv venv
venv\Scripts\activate

# For macOS/Linux
python3 -m venv venv
source venv/bin/activate

3. Install Dependencies
This project comes with a requirements.txt file to install all necessary libraries easily.

pip install -r requirements.txt

4. Set Up Your API Key
You need a free API key from NewsAPI.org.
Create a file named .env in the root directory of the project.

Add your API key to the file like this:

NEWS_API_KEY="YOUR_ACTUAL_API_KEY_HERE"

📈 How to Use the Project
The pipeline is designed to be run in a sequence of scripts.

Step 1: Collect Aligned Data
Run the following scripts to fetch the latest 30 days of stock and news data. They will be saved in the data_news/raw/ or data_stock/raw  directory.

Data_collection _fetching_news.ipynb
Data_collection_stock_data.ipynb

Step 2: Run the Full Analysis and Visualization
This single script executes the rest of the pipeline: sentiment analysis, aggregation, merging, and visualization.

final_output.ipynb

📊 Project Outcome & Visualization
The script will generate a final processed data file at data/processed/AAPL_final_analysis_data.csv

Most importantly, it will display a chart visualizing the relationship between Apple's stock price and the daily news sentiment.

💡 Challenges & Learnings
This project involved several real-world data science challenges:

API Limitations: The free NewsAPI plan only allows fetching recent news, which required pivoting the project from a historical analysis to a more dynamic rolling analysis. This is a common constraint when working with external data sources.

Timestamp Alignment: The biggest challenge was correctly merging the two time-series datasets. Initial attempts failed due to mismatched date ranges and different date formats (YYYY-MM-DD vs. DD-MM-YYYY), which required careful data cleaning and a unified collection strategy.

Data Cleaning: The raw CSV files from our initial data source contained extra header rows, which caused KeyError and ValueError exceptions. The pd.read_csv function had to be customized to skip these rows and correctly assign column names.

🔮 Future Improvements
Analyze Different Stocks: The scripts can be easily modified to analyze other tickers like 'TSLA', 'GOOG', or 'MSFT'.

Automate Data Collection: Use a scheduler like Windows Task Scheduler or a cron job on Linux to run the collection scripts automatically every day.

Build an Interactive Dashboard: Use the final CSV output as a data source for an interactive dashboard in a tool like Tableau or Power BI.