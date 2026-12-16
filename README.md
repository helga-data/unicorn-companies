# Unicorn Companies Analysis (Power BI)

An interactive two-page Power BI report analyzing global unicorn companies—privately held startups valued at over **\$1 billion** (dataset snapshot as of **March 2022**, sourced from Maven Analytics / Wikipedia).

Rather than looking at headline valuations alone, this analysis evaluates **net value** (valuation minus capital raised), **return on investment (ROI)**, **time-to-unicorn trends**, **sector concentration**, and **global startup hubs**.

---

## Dashboard Preview

### 1. Overview & Industry Breakdown

![Overview and Industry Breakdown](images/page1_overview_industry.png)

### 2. Geographic Distribution & Top Investors

![Geographic Distribution and Top Investors](images/page2_geography_investors.png)

*(Note: Update the image paths above to match the filenames in your repository.)*

---

## Key Business Questions

1. **Growth Trajectory:** How has the creation of new unicorn companies trended over time?
2. **Speed to Scale:** How long does it typically take for a startup to reach a \$1B+ valuation, and how has that timeline shifted?
3. **Sector Performance:** Which industries produce the most unicorns, and which sectors deliver the highest valuations and capital efficiency (ROI)?
4. **Capital Efficiency:** Which individual companies generate the highest return on invested capital?
5. **Geographic Hubs:** Which continents, countries, and cities dominate the global unicorn ecosystem, and do specific cities specialize in certain sectors?
6. **Top Investors:** Which venture capital firms have backed the highest number of unicorn startups?

---

## Executive Summary & Key Findings

* **Headline vs. Net Unicorn Count:** Out of **1,074** listed unicorn companies through early 2022, only **599** retain a **net value above \$1 billion** once total funding raised is deducted from valuation.
* **2021 Surge:** Unicorn creation accelerated steadily after 2014 and peaked sharply in **2021 with 520 new unicorns** before cooling in 2022 (`116` through March).
* **Time to Reach Unicorn Status:** Companies most frequently reach unicorn status in **5–6 years** (`267` companies), with an overall **mean of 7.0 years** and a **median of 6.0 years**. Earlier cohorts took longer to hit the \$1B mark, peaking around 2011.
* **Sector Leaders & Skewed Valuations:**
  * **Fintech** (`224`, `20.9%`) and **Internet Software & Services** (`205`, `19.1%`) lead all sectors, together accounting for **40%** of all unicorns, followed by **E-commerce & Direct-to-Consumer** (`111`), **Health** (`74`), and **Artificial Intelligence** (`73`).
  * Across all unicorns, the **average valuation is \$3.46B** while the **median valuation is \$2.00B**, highlighting strong upward skew from mega-valuations. **AI** leads in average valuation, while **Internet Software & Services** leads in both average and median ROI.
  * **Zapier** ranks #1 in ROI (`399,900%`) due to achieving a \$4B valuation on minimal raised capital.
* **Geographic Concentration:**
  * **North America** (`589`, `54.8%`), **Asia** (`310`, `28.9%`), and **Europe** (`143`, `13.3%`) account for **97.0%** of all unicorns.
  * At the country level, the **United States** (`562`, `52.3%`) and **China** (`173`, `16.1%`) together house **68.4%** of global unicorns.
* **Global Industry Hubs:**
  * **San Francisco** (`152`) leads overall and dominates *Internet Software & Services* and *Fintech*.
  * **New York City** (`103`) is a major hub for *Fintech*, *Internet Software*, and *Health Tech*.
  * **London** (`34`) serves as Europe's primary *Fintech* hub.
  * **Beijing** (`63`) specializes in *E-commerce & Direct-to-Consumer* and *AI*, while **Shanghai** (`44`) stands out as a key hub for *Auto & Transportation*.
* **Most Active Investors:** **Accel** leads all investors with **60** unicorn investments, followed by **Tiger Global Management** (`55`) and **Andreessen Horowitz** (`52`).

---

## Report Structure

### Page 1: Overview and Industry Breakdown

* **Historical Timeline:** Annual count of new unicorns (2007–2022) using a continuous time axis.
* **Time-to-Unicorn Distribution & Trend:** Frequency distribution by year brackets (`0–2 yrs` to `21+ yrs`) alongside a historical trendline of average years to unicorn status.
* **Industry Benchmarking:** Sector share breakdown plus comparative bar charts contrasting **Mean vs. Median Valuation** and **Mean vs. Median ROI** across industries to expose outlier skew.

### Page 2: Geographic Distribution and Top Investors

* **Global Footprint:** Interactive Azure Map paired with summary tables for Top Continents, Top Countries, and Top Cities (with `% of Companies` and total valuations).
* **Interactive Industry Slicer:** Allows users to filter geographic hubs, top ROI companies, and investor activity by sector.
* **Capital Efficiency & Investor Rankings:** Table of the Top 5 High-ROI Unicorns (showing Valuation, Net Value, and ROI) and Top 10 Investors by portfolio unicorn count.

---

## Technical Implementation

### Data Modeling & Measures

To separate raw headline valuation from true value creation above invested capital, calculated columns/measures were organized inside a dedicated **Measures Table**:

* **Net Value:**

  ```dax
  Net Value = 'Unicorn Companies'[Valuation] - 'Unicorn Companies'[Funding]
  ```
* **Net ROI:**

  ```dax
  Net ROI = 
  DIVIDE(
      'Unicorn Companies'[Net Value],
      'Unicorn Companies'[Funding],
      BLANK()
  )
  ```
* **Additional Core DAX Measures:**
  * `Total Number of Unicorns` & `Unicorns over 1bn Net Value`
  * `Avg Valuation` & `Median Valuation`
  * `Average ROI`, `Median ROI`, & `Avg MOIC` (Multiple on Invested Capital)
  * `Avg Nr of Yrs to Become U` & `Median Nr of Yrs to Become U`
  * Geographic share calculations: `% of Companies`, `% of Companies by Continent`, `% of Companies by Country`, and `% of Companies by City`

---

## Repository Contents

```text
├── Unicorn_Companies_Analysis.pbix   # Interactive Power BI report file
├── images/
│   ├── page1_overview_industry.png   # Screenshot of Page 1
│   └── page2_geography_investors.png # Screenshot of Page 2
└── README.md                         # Project documentation
```

---

## How to Use

1. Clone or download this repository.
2. Open `Unicorn_Companies_Analysis.pbix` in **Power BI Desktop** (free).
3. Use the top-right navigation buttons to switch between pages and the left-hand **Industry** slicer on Page 2 to explore sector-specific hubs and investors.

---

## Data Source

* **Dataset:** Unicorn Companies (as of March 2022) — provided by [Maven Analytics](https://www.mavenanalytics.io/) (originally compiled from Wikipedia / CB Insights).