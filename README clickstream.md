# Online Shopping Clickstream & Customer Behaviour Analysis using Python

## Problem
An e-commerce company wants to understand how users interact with its website and find patterns in online shopping behaviour. This project studies the clicks of users in an online clothing shop to find what attracts attention and what is linked to stronger engagement.

## Dataset
UCI Clickstream Data for Online Shopping: https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping
(165,474 clicks from 24,026 sessions, 14 columns, April to August 2008. File: `e-shop clothing 2008.csv`, separator `;`)

**Important:** every row is one click. The data has no purchase or order column, so real purchases and conversion cannot be measured. Engaged sessions (10 or more clicks) are used as a stand-in for strong interest.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Steps
1. **Data understanding:** checked shape, data types and summary statistics, renamed the long column names, and wrote a data dictionary
2. **Data cleaning:**
   - No missing values were found
   - No duplicate rows were found
   - Added readable names for the codes (categories, colours, photo location, photo type and countries)
   - Created `country_group` (Poland or other countries) and `date` for the time series
   - Created a session table (one row per visit) with clicks, different products viewed, average price, deepest page reached and an engaged flag
3. **Outlier check** with the IQR rule: 1,923 in price, 1,962 in clicks per session and 1,582 in different products per session. They were kept, as they are real users (the longest session has 195 clicks). Charts hide the longest 1% of sessions so the shape is visible
4. **Analysis** of categories, pages, price, countries, photo locations, colours, browsing depth and engagement, plus grouped statistics and cross-tabulations
5. **19 visualisations:** 3 histograms, 3 box plots, 3 bar charts, 2 count plots, 2 scatter plots, 1 correlation heatmap, 1 time series and 4 additional charts, each with its purpose and insight
6. **Answers to the 9 questions, insights, recommendations and limitations**

## Key Insights
- **Categories:** trousers get the most attention, with about **30%** of all clicks (49,742). Sale, blouses and skirts get about 23% each.
- **Pages:** **56.5%** of clicks are on page 1, then 24.8% on page 2, 11.7% on page 3, 5.4% on page 4 and 1.7% on page 5.
- **Page locations:** the top left (20.9%) and top middle (20.2%) get the most clicks. The right side is the weakest (top right 13.1%, bottom right 12.5%).
- **Visit length:** most visits are short, with a median of 4 clicks. Only **21.7%** of sessions are engaged (10 or more clicks). The longest session has 195 clicks.
- **Browsing depth:** the deeper users go, the more engaged they are. About 5% of sessions that stayed on page 1 were engaged, against about **62%** of sessions that reached page 5.
- **Price:** most clicks are on mid-priced items ($25 to $65), and the link between price and clicks is weak (0.26). Cheaper trousers get more clicks (65.8% of trousers clicks), but in skirts, blouses and sale, items priced above the category average get more.
- **Countries:** Poland generates **81%** of all clicks, followed by the Czech Republic (10.9%) and Lithuania (2.5%). Polish and other users browse in almost the same way (about 21.7% engaged in both).
- **Colours:** black (29,764 clicks) and blue (29,259 clicks) attract the most attention. Bright colours get far fewer clicks.
- **Time:** activity was highest in early April and then stayed fairly steady at about 1,000 to 1,500 clicks per day. April had the most clicks (48,199) and August the fewest (14,148, as the data stops in mid-August).
- **Engagement:** it is strongly linked with the number of different products viewed (0.72), clicks (0.71) and the deepest page reached (0.46), but not with price (-0.05) or country (0.00).

## Recommendations
1. Give trousers the most space and promotion, and work on lifting interest in skirts, blouses and sale.
2. Put the best-selling and most profitable products on page 1, in the top left and top middle positions.
3. Make it easy to move deeper in the shop, with "next page" links and "you may also like" suggestions.
4. Do not rely on low prices alone. Use pricing by category and test price and display changes before applying them to the whole shop.
5. Focus marketing on Poland and the Czech Republic, and run a small test in other countries before investing there.

## Limitations
- There is no purchase or order column, so real purchases and conversion cannot be measured. Engaged sessions are only a stand-in.
- The data covers only April to August 2008 and one clothing shop, so patterns may be different today.
- About 81% of clicks come from Poland, so results for other countries are based on small numbers.
- Each row is a click, so one user with a very long session can add a lot of rows.
- Relationships do not prove cause. Deeper browsing goes with longer sessions partly because a longer session has more chances to reach deeper pages.

## Repository Structure
```
Clickstream-Shopping-Analysis/
├── Clickstream_EDA.ipynb
├── e-shop clothing 2008.csv
├── README.md
├── Clickstream_EDA_Report.pdf
└── Clickstream_Presentation.pptx
```

## How to Run
1. Get the dataset file `e-shop clothing 2008.csv` from this repository, or download it from the UCI link above.
2. Open `Clickstream_EDA.ipynb` in Google Colab.
3. Upload the CSV file using the folder icon on the left.
4. Check that the path in the `read_csv` line matches the uploaded file (it uses `sep=";"`), then run all cells.
