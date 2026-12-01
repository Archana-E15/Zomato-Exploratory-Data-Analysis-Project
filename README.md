# Zomato Restaurant Data Analysis

## Project Overview
An exploratory data analysis (EDA) project using Python to understand restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people in the supplied Zomato dataset.

The analysis uses Pandas for data preparation and summarization, and Matplotlib and Seaborn for visualizing patterns.

## Tools & Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The supplied CSV file, `zomato_data(1).csv`, contains 148 restaurant records and 7 columns.

| Column | Description |
|---|---|
| Restaurant Name | Restaurant name |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Customer votes |
| Approx_Cost(For Two People) | Approximate cost for two |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
- Converted ratings from text format (e.g., `4.1/5`) to numeric values.
- Standardized column names to lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values and duplicate records.
- Confirmed that the dataset contains no missing values or fully duplicated rows.

## Exploratory Data Analysis
The project addresses the following questions using grouped summaries and visualizations:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings
- Dining is the most common category, representing 74.3% of records, and received the highest total votes (20,363).
- Table booking is available in only 8 records (5.4%).
- Empire Restaurant has the highest vote count (4,884), followed by Meghana Foods (4,401).
- Restaurant ratings and customer votes show a moderate positive correlation (approximately 0.49).
- The other category has the highest average rating (3.91/5).
- The overall average rating is 3.63, while 3.8 is the most frequent rating.
- Buffet restaurants have the highest average approximate cost for two (671.43).
- Restaurants offering online ordering have a higher average rating (3.86) than those without online ordering (3.49).
- Dining has the highest number of records without online ordering (77).

## Conclusion
The analysis shows that Dining is the largest restaurant category and receives the highest total customer votes, while Buffet has the highest average cost for two. The other category has the highest average rating, but includes relatively few records.

Table booking is uncommon, and online-ordering availability is associated with higher ratings in this sample.

These findings describe the 148 supplied restaurant records and should not be generalized to all Zomato restaurants.
