import yfinance as yf
import pandas as pd
import requests
from bs4 import BeautifulSoup, XMLParsedAsHTMLWarning
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import warnings

# Suppress all warnings
warnings.filterwarnings("ignore", category=FutureWarning)
warnings.filterwarnings("ignore", category=XMLParsedAsHTMLWarning)

# ─────────────────────────────────────────
# make_graph Function (FIXED)
# ─────────────────────────────────────────
def make_graph(stock_data, revenue_data, stock):
    fig = make_subplots(rows=2, cols=1,
                        shared_xaxes=True,
                        subplot_titles=("Historical Share Price",
                                        "Historical Revenue"),
                        vertical_spacing=0.3)

    stock_data_specific = stock_data[stock_data.Date <= '2021-06-14']
    revenue_data_specific = revenue_data[revenue_data.Date <= '2021-04-30']

    fig.add_trace(go.Scatter(
                    x=pd.to_datetime(stock_data_specific.Date,
                                     format='mixed'),
                    y=stock_data_specific.Close.astype("float"),
                    name="Share Price"),
                    row=1, col=1)

    fig.add_trace(go.Scatter(
                    x=pd.to_datetime(revenue_data_specific.Date,
                                     format='mixed'),
                    y=revenue_data_specific.Revenue.astype("float"),
                    name="Revenue"),
                    row=2, col=1)

    fig.update_xaxes(title_text="Date", row=1, col=1)
    fig.update_xaxes(title_text="Date", row=2, col=1)
    fig.update_yaxes(title_text="Price ($US)", row=1, col=1)
    fig.update_yaxes(title_text="Revenue ($US Millions)", row=2, col=1)

    fig.update_layout(
        showlegend=False,
        height=900,
        title=stock,
        xaxis_rangeslider_visible=True)

    fig.show()
# ─────────────────────────────────────────

# ─────────────────────────────────────────
# Exercise 1 — Tesla Stock Data
# ─────────────────────────────────────────
tesla = yf.Ticker("TSLA")
tesla_data = tesla.history(period="max")
tesla_data.reset_index(inplace=True)
tesla_data['Date'] = tesla_data['Date'].dt.tz_localize(None)
print("Tesla Stock Data (First 5 rows):")
tesla_data.head()
# ─────────────────────────────────────────
# Exercise 2 — Tesla Revenue
# ─────────────────────────────────────────
url_tesla = "https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm"

html_data_tesla = requests.get(url_tesla).text
soup_tesla = BeautifulSoup(html_data_tesla, 'html5lib')

tesla_revenue = pd.DataFrame(columns=["Date", "Revenue"])

for table in soup_tesla.find_all("table"):
    for row in table.find_all("tr"):
        col = row.find_all("td")
        if len(col) == 2:
            date = col[0].text.strip()
            revenue = col[1].text.strip()
            if date and revenue:
                tesla_revenue = pd.concat([
                    tesla_revenue,
                    pd.DataFrame({"Date": [date],
                                  "Revenue": [revenue]})
                ], ignore_index=True)

tesla_revenue["Revenue"] = tesla_revenue["Revenue"].str.replace(
    r',|\$', "", regex=True)
tesla_revenue.dropna(inplace=True)
tesla_revenue = tesla_revenue[tesla_revenue['Revenue'] != ""]
tesla_revenue.reset_index(drop=True, inplace=True)

print("Tesla Revenue Data (Last 5 rows):")
tesla_revenue.tail()
# ─────────────────────────────────────────
# Exercise 3 — GameStop Stock Data
# ─────────────────────────────────────────
gme = yf.Ticker("GME")
gme_data = gme.history(period="max")
gme_data.reset_index(inplace=True)
gme_data['Date'] = gme_data['Date'].dt.tz_localize(None)
print("GameStop Stock Data (First 5 rows):")
gme_data.head()
# ─────────────────────────────────────────
# Exercise 4 — GameStop Revenue
# ─────────────────────────────────────────
url_gme = "https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/stock.htm"

html_data_gme = requests.get(url_gme).text
soup_gme = BeautifulSoup(html_data_gme, 'html5lib')

gme_revenue = pd.DataFrame(columns=["Date", "Revenue"])

for table in soup_gme.find_all("table"):
    for row in table.find_all("tr"):
        col = row.find_all("td")
        if len(col) == 2:
            date = col[0].text.strip()
            revenue = col[1].text.strip()
            if date and revenue:
                gme_revenue = pd.concat([
                    gme_revenue,
                    pd.DataFrame({"Date": [date],
                                  "Revenue": [revenue]})
                ], ignore_index=True)

gme_revenue["Revenue"] = gme_revenue["Revenue"].str.replace(
    r',|\$', "", regex=True)
gme_revenue.dropna(inplace=True)
gme_revenue = gme_revenue[gme_revenue['Revenue'] != ""]
gme_revenue.reset_index(drop=True, inplace=True)

print("GameStop Revenue Data (Last 5 rows):")
gme_revenue.tail()
# ─────────────────────────────────────────
# Exercise 5 — Tesla Dashboard
# ─────────────────────────────────────────
make_graph(tesla_data, tesla_revenue, 'Tesla')
# ─────────────────────────────────────────
# Exercise 6 — GameStop Dashboard
# ─────────────────────────────────────────
make_graph(gme_data, gme_revenue, 'GameStop')
# ─────────────────────────────────────────
# Verify Answers for Q5 and Q6
# ─────────────────────────────────────────

# Q5 - Tesla Revenue Last Row
print("Tesla Revenue Last Row:")
print(tesla_revenue.tail(1))

# Q6 - GameStop Close on 2002-02-13
print("\nGameStop Close on 2002-02-13:")
print(gme_data[gme_data['Date'] == '2002-02-13'][['Date', 'Close']])
