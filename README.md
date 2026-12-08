# Restaurant Market Dashboard (Power BI)

An interactive Power BI report analysing a restaurant listings dataset by city and locality: how big each market is, how well restaurants are rated, how price relates to rating, and where delivery coverage is missing.

Built as a group project (Group 14).

## Business questions

1. **Market overview:** how many restaurants are there in each city, what do they cost, and how are they rated?
2. **Market landscape:** where are the 4+ rated restaurants, and does a higher price mean a better rating?
3. **Delivery network gap:** which well-rated, popular restaurants are not yet delivering, and so are potential partner leads?
4. **Quality hotspots:** which localities have the highest concentration of poorly rated restaurants?

## Report pages

| Page | What it shows |
|---|---|
| **1. Overview** | KPI cards (total restaurants, average cost for two, average rating, % delivering vs not delivering, budget vs luxury restaurant counts), restaurants by city, rating distribution, city map and a city slicer |
| **2. Market Landscape** | Map of restaurants rated 4+ by locality, and a scatter plot of average cost for two vs rating (bubble size = votes) |
| **3. Delivery Network Gap** | Count of high-potential leads and a table of those restaurants with city, locality, cuisines, rating, votes and cost |
| **4. Poorly rated localities** | Decomposition tree drilling from city to locality to restaurant |

Navigation buttons link the pages in order, and the city slicer filters each page.

## Measures

Custom DAX measures include **% of Restaurants with Delivery**, **No Delivery %**, **Budget Restaurants**, **Luxury Restaurants** and **High-Potential Leads**.

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows).
2. Download `Restaurant-Data-Dashboard.pbix` from this repository and open it.

## Tools

Power BI Desktop · DAX · Power Query
