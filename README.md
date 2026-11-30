Zomato Restaurant Data: Exploratory Data Analysis

An exploratory data analysis (EDA) of a Zomato restaurant dataset using Python. The project cleans the data and answers ten questions about restaurant types, votes, ratings, cost, table booking and online ordering.

Table of Contents
Objectives
Dataset
Tools and Libraries
Project Structure
Getting Started
Data Cleaning
Analysis Questions
Key Insights
Conclusion
Limitations
Objectives
Load, inspect and understand the structure of the dataset.
Clean the data: convert ratings to numbers, standardise column names, and check for missing values and duplicates.
Find which restaurant types receive the most votes and which are most common.
Study the relationship between ratings and votes.
Compare average rating and average cost for two across restaurant types.
Examine how table booking and online ordering are distributed, and whether online ordering is linked to higher ratings.
Dataset

zomato_data.csv contains 148 records and 7 columns, one row per restaurant listing.

Column	Description
Restaurant Name	Name of the restaurant
Online_Order	Whether online ordering is offered (Yes/No)
Book_Table	Whether table booking is offered (Yes/No)
Rate	Customer rating out of 5, stored as text such as 4.1/5
Votes	Number of customer votes
Approx_Cost(For Two People)	Approximate cost for two people
Listed_In(Type)	Category: Buffet, Cafes, Dining or other
Tools and Libraries
Python 3
Jupyter Notebook
pandas
NumPy
Matplotlib
Seaborn
Project Structure
.
├── zomatoEDA.ipynb                 # Main analysis notebook
├── zomato_data.csv                 # Dataset
├── Zomato_EDA_Project_Report.docx  # Full written report (optional)
└── README.md
Getting Started
Clone the repository:
bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
Install the dependencies:
bash
pip install pandas numpy matplotlib seaborn notebook
Launch Jupyter and open the notebook:
bash
jupyter notebook zomatoEDA.ipynb
Make sure zomato_data.csv is in the same folder as the notebook, then run all cells.
Data Cleaning
Convert ratings to numbers: Rate values like 4.1/5 are split at / and converted to float.
Standardise column names: all column names are converted to lowercase.
Rename the cost column: approx_cost(for two people) becomes approx_cost.
Check data quality: there are no missing values and no duplicate rows.
Analysis Questions
How many customer votes has each restaurant type received?
How many restaurants offer table booking?
Which five restaurants have the highest number of votes?
Is there a relationship between restaurant ratings and customer votes?
What is the average rating for each restaurant type?
Which restaurant type is most common in the dataset?
What ratings do restaurants most commonly receive?
Which restaurant type has the highest average cost for two people?
Do restaurants offering online ordering have higher ratings?
Which restaurant types have more records without online ordering?

Visualisations used: pie chart, horizontal bar chart, scatter plot, count plot, histogram, box plot and heatmap.

Key Insights
Dining restaurants account for 74.3% of the dataset, making them the most common restaurant type.
Dining restaurants received the highest total customer votes, with 20,363 votes.
Only 8 restaurants (5.4%) offer table booking, while 140 (94.6%) do not.
Empire Restaurant has the highest vote count, with 4,884 votes, followed by Meghana Foods with 4,401 votes.
Restaurant ratings and customer votes show a moderate positive correlation of approximately 0.49.
The "other" restaurant category has the highest average rating, at approximately 3.91 out of 5.
The most frequently occurring restaurant rating is 3.8, while the overall average rating is approximately 3.63.
Buffet restaurants have the highest average approximate cost for two people, at 671.43.
Restaurants offering online ordering have a higher average rating (3.86) than restaurants without online ordering (3.49).
Dining restaurants have the highest number of records without online ordering, with 77 records marked No.
Conclusion

Dining is the largest category and has the highest total votes, while Buffet has the highest average cost for two. The "other" category has the highest mean rating but includes few records. Table booking is uncommon, and online-ordering availability is associated with higher ratings in this sample.

Limitations
The analysis covers only the 148 supplied records and should not be generalised to all Zomato restaurants.
The "other" category has just 8 records, so its averages are less reliable.
Some restaurants (for example, Onesta) appear more than once under different categories.
The link between online ordering and ratings is an association, not proof of cause.
