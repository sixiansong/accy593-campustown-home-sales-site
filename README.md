# College-Town Home Sales

A report page that answers ten questions about home sales in 18 college-town cities and 11 campus areas. It also has an interactive Explore section, two insights, and a data and methods section.

**Live site:** https://sixiansong.github.io/accy593-campustown-home-sales-site/

## What the site answers

- **Q1–Q10:** each question has an answer, a chart and a table. Q7 to Q10 also have controls for the visitor to change.
- **Explore the sales:** filters for campus area or city, year, bedrooms, price range, living area and home features. Key numbers, a two-area comparison and a sortable table update as you filter. The filters are saved in the page address, so a copied link shows the same view.
- **Insights:** P1 explains the price rule and how it changes the results. P2 describes how the site was built.
- **Data and methods:** the rules used to compute every number.

Headline answers, with the default settings:

- **Q1:** Davis, CA has the highest median sale price, $889,000, from 941 valid sales.
- **Q2:** Athens, GA has the largest gap between its mean and median when every row is used: its mean is 32.8% above its median.
- **Q3:** 3 cities change rank when the price rule is applied. Athens, GA moves from 9 to 11, Madison, WI from 10 to 9, and State College, PA from 11 to 10.
- **Q4:** University of Illinois Urbana-Champaign had the largest increase in median sale price from 2024 to 2025, +7.6%. University of California, Davis (−1.7%) and The University of North Carolina at Chapel Hill (−4.6%) had decreases.
- **Q5:** University of Georgia is the slowest campus area, with a median of 27.0 days on market. Four campus areas tie for the fastest at 7.0 days: University of Illinois Urbana-Champaign, University of Michigan, University of Virginia and University of Wisconsin-Madison.
- **Q6:** University of Illinois Urbana-Champaign has the highest total annual tax as a percent of sale price, at 1.9%. Purdue University has the lowest, at 0.6%.
- **Q7:** for 3 bedrooms, Champaign, IL has the lowest median sale price, $215,000, from 1,106 sales.
- **Q8:** for sales priced from $200,000 to $400,000, Champaign, IL, Madison, WI and Savoy, IL tie for the shortest median days on market, at 6.0 days.
- **Q9:** for Champaign, IL in 2025, June has the most sales: 86 of 717.
- **Q10:** for University of Illinois Urbana-Champaign, at $400,000 or less with at least 3 bedrooms, the median distance to campus is 2.8 miles, from 2,601 sales.
- **Explore:** with every filter set to "all", the page shows 35,371 valid sales, a median sale price of $410,000, a median of 11.0 days on market and a median distance to campus of 3.4 miles.

## The data

The data is `data/college_town_home_sales.csv`, with 35,442 rows. Each row is one completed sale, and `listing_id` is the key. Rows are never removed because two sales share a street address.

## Rules used

- **Price rule.** A valid price is a sale price from $10,000 to $5,000,000, inclusive. There are 40 sales under $10,000, and the lowest is $0. There are 31 sales over $5,000,000, and the highest is $81,510,000 in Athens, GA. That leaves 35,371 valid sales. The rule applies to Q1, Q4, Q5, Q6, Q7, Q8, Q10, Explore and the price-rule side of Q3. Q6 also keeps only sales whose annual tax is above $0 and below 10% of the sale price. Q2 uses all rows, and Q9 uses all rows that have a sale date.
- **Days on market.** Contract date minus list date, in days. Only rows with both dates are used. A blank date is not treated as zero.
- **Blanks.** A blank garage, basement or fireplace value counts as Unknown, never No. A blank or 0 living area is left out only while the living-area range is narrowed from its full extent.
- **Cities and campus areas.** A city is a city and state together, such as "Champaign, IL". A campus area is the `university` column.
- **Medians and means.** The median is the middle value, or the average of the two middle values when the count is even. The mean is the sum divided by the count. Q2's gap is (mean minus median) divided by the median.
- **Ties.** When two or more cities or campus areas tie, all of them are reported.
- **Rounding.** Prices are whole dollars. Percents, days and miles have one decimal place. Counts and ranks are whole numbers.
- **Text columns.** `zipcode`, `county_fips` and `parcel_number` are read as text.

Every number on the page is computed in the browser from the CSV. None is typed in by hand. The data description sheet in `docs/data_description_sheet.md` lists the known problems with the data.

## How it was built

Built with Claude Code on the web, directed through a Claude chat that also checked the numbers independently, with the instructor's approval. The page is plain HTML, CSS and JavaScript, with no build step and no server-side code. The map uses Leaflet 1.9.4 with OpenStreetMap tiles. GitHub Pages publishes the repository's files from `main`. `AGENT_LOG.md` records each round of work.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
