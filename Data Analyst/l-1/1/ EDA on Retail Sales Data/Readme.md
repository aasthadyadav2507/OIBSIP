Retail Sales Data -- Exploratory Data Analysis (EDA)
Project Overview
This project performs Exploratory Data Analysis (EDA) on a retail sales
dataset to uncover sales patterns, customer behaviour trends, product
performance, and actionable business insights.

The analysis is carried out using Python in Jupyter Notebook.
Project Objectives
- Inspect the dataset structure, data types, missing values, and
  duplicate records.
- Calculate descriptive statistics for numerical columns.
- Analyse monthly and quarterly sales trends.
- Explore customer demographics, including age groups and gender
  distribution.
- Identify the top 10 best-selling products.
- Compare revenue across product categories.
- Examine relationships between numerical variables using a
  correlation heatmap.
- Create at least one additional visualisation to identify a useful
  business insight.
- Summarise findings and provide at least three actionable business
  recommendations.
Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
Dataset
Use a retail sales CSV dataset. The analysis in this README assumes the
following columns are available:

  Column               Description
  Transaction ID     Unique transaction identifier
Date               Date of the transaction
Customer ID        Customer identifier
Gender             Customer gender
Age                Customer age
Product Category   Category of the purchased product
Quantity           Number of units purchased
Price per Unit     Price of one unit
Total Amount       Total transaction amount

Important: The actual dataset, row count, date range, missing-value
counts, and analysis results should be documented after running the
notebook. Do not assume these values before inspecting your selected CSV
file.
Repository Structure
Retail_Sales_EDA/
│
├── Dataset/
│   └── Retail_Sales.csv
│
├── Notebook/
│   └── Retail_Sales_EDA.ipynb
│
├── Output/
│   └── Charts/
│
└── README.md
Setup and Installation
1. Clone the repository
git clone <your-repository-url>
cd Retail_Sales_EDA
2. Install the required libraries
pip install pandas numpy matplotlib seaborn jupyter
3. Start Jupyter Notebook
jupyter notebook
Open Notebook/Retail_Sales_EDA.ipynb and run the cells in order.
Analysis Workflow
1. Load and inspect the dataset
- Read the CSV file using Pandas.
- Check the number of rows and columns.
- Review column names and data types.
- Check missing values and duplicate records.
- Convert the Date column to a datetime data type.
2. Descriptive statistics
Calculate the following for relevant numerical columns:
- Mean
- Median
- Mode
- Standard deviation
- Minimum and maximum values
- Quartiles
3. Time-series analysis
- Group sales by month and plot the monthly trend using a line chart.
- Group sales by quarter and compare quarterly performance.
- Use the results to identify periods of higher or lower sales.
4. Customer demographics
- Create meaningful age groups.
- Visualise the customer distribution by age group.
- Analyse the gender breakdown.
- Compare sales across demographic groups where the dataset supports
  it.
5. Product analysis
- Identify the top 10 best-selling products if a product-level field
  is available.
- If the dataset contains only Product Category, analyse the top
  categories instead; do not describe categories as individual
  products.
- Calculate and visualise revenue by product category using a bar
  chart.
6. Correlation analysis
- Select appropriate numerical variables.
- Calculate their correlation matrix.
- Display the matrix using a Seaborn heatmap.
- Interpret relationships carefully; correlation does not prove
  causation.
7. Additional visualisation
Create at least one further chart that reveals a useful pattern. Choose
the chart based on the available columns and the questions raised by the
initial analysis. For example, compare average transaction value across
age groups or sales by gender.
8. Observations and recommendations
Add a Markdown cell after each chart explaining:
1. What the chart shows.
2. The main pattern observed in the actual results.
3. Why the finding may matter to the business.
Finish with at least three specific recommendations supported by the
analysis.
Business Recommendations
Complete this section after analysing the actual dataset. Possible
recommendation areas include:
1. Inventory planning: Use the observed monthly and quarterly sales
   patterns to plan stock levels for periods of higher demand.
2. Marketing strategy: Use customer demographic patterns to develop
   relevant campaigns, provided the dataset shows meaningful
   differences between groups.
3. Product and category strategy: Prioritise products or categories
   with strong sales performance and investigate weak performers before
   changing stock or promotions.
4. Sales planning: Use the observed sales trends to support
   realistic targets and promotional planning.
Only retain recommendations that are supported by your analysis. Add the
relevant chart or metric as evidence.
Key Findings
Fill in this section after completing the notebook:
- Dataset size: \(Add number of rows and columns\)
- Date range: \(Add start and end dates\)
- Missing values: \(Summarise the missing-value check\)
- Duplicate records: \(Add duplicate count\)
- Best-performing month/quarter: \(Add result from your analysis\)
- Top product or category: \(Add result supported by the available
  columns\)
- Customer demographic insight: \(Add an observed result\)
- Correlation insight: \(Add a relevant observed relationship\)
Project Deliverables
- Jupyter Notebook containing the analysis.
- Charts saved in the Output/Charts/ folder.
- Written observations after visualisations.
- Conclusion with at least three evidence-based business
  recommendations.
Author
Name: \(Your Name\)
Project: Retail Sales Data -- Exploratory Data Analysis
Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook