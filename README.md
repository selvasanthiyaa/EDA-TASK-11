README – Exploratory Data Analysis (EDA) Task 11
1. Project Title
Exploratory Data Analysis on Automobile Dataset

2. Overview
This project performs Exploratory Data Analysis (EDA) on an automobile dataset using Python. The analysis examines the dataset structure, checks missing values, converts selected columns, fills missing normalized-loss values, creates new categorical features, and summarizes vehicles by body style and engine location.

3. Objectives
Load and inspect the automobile dataset.
Identify missing values and calculate their percentages.
Replace the ? placeholder with missing values.
Convert normalized-losses to numeric data.
Fill missing normalized-losses using body-style medians and the overall median.
Create risk_category and vehicle_type columns.
Summarize vehicle counts and average values by body style and engine location.
4. Tools and Libraries
Python
Jupyter Notebook / Google Colab
Pandas
NumPy
Matplotlib
Seaborn
5. Dataset Description
Dataset: Automobile_data.csv

The dataset contains 205 rows and 26 columns. It includes vehicle details such as make, fuel type, body style, drive wheels, engine size, horsepower, mileage, and price.

6. Importing Libraries
Code
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
Output
The required libraries were imported successfully.

7. Loading the Dataset
Code
df = pd.read_csv("/content/Automobile_data.csv")
Output
The CSV file was loaded into a Pandas DataFrame.

8. Displaying the First Five Records
Code
print(df.head())
Output
   symboling normalized-losses         make fuel-type aspiration num-of-doors  \
0          3                 ?  alfa-romero       gas        std          two   
1          3                 ?  alfa-romero       gas        std          two   
2          1                 ?  alfa-romero       gas        std          two   
3          2               164         audi       gas        std         four   
4          2               164         audi       gas        std         four   

    body-style drive-wheels engine-location  wheel-base  ...  engine-size  \
0  convertible          rwd           front        88.6  ...          130   
1  convertible          rwd           front        88.6  ...          130   
2    hatchback          rwd           front        94.5  ...          152   
3        sedan          fwd           front        99.8  ...          109   
4        sedan          4wd           front        99.4  ...          136   

   fuel-system  bore  stroke compression-ratio horsepower  peak-rpm city-mpg  \
0         mpfi  3.47    2.68               9.0        111      5000       21   
1         mpfi  3.47    2.68               9.0        111      5000       21   
2         mpfi  2.68    3.47               9.0        154      5000       19   
3         mpfi  3.19     3.4              10.0        102      5500       24   
4         mpfi  3.19     3.4               8.0        115      5500       18   

  highway-mpg  price  
0          27  13495  
1          27  16500  
2          26  16500  
3          30  13950  
4          22  17450  

[5 rows x 26 columns]
9. Displaying the Last Five Records
Code
print(df.tail())
Output
     id             date     price  bedrooms  bathrooms
200         -1                95  volvo       gas        std         four
201         -1                95  volvo       gas      turbo         four
202         -1                95  volvo       gas        std         four
203         -1                95  volvo    diesel      turbo         four
204         -1                95  volvo       gas      turbo         four
The last five records displayed the final Volvo records in the dataset.

10. Dataset Shape
Code
print("Dataset Shape:", df.shape)
Output
Dataset Shape: (205, 26)
The dataset contains 205 rows and 26 columns.

11. Dataset Information
Code
print(df.info())
Output
RangeIndex: 205 entries, 0 to 204
Data columns (total 26 columns)
All columns contain 205 non-null values before replacing '?'.

Data types:
float64 - 5 columns
int64   - 5 columns
object  - 16 columns

Memory usage: 41.8+ KB
12. Replacing '?' with Missing Values
Code
df.replace('?', np.nan, inplace=True)
Output
The ? placeholders were replaced with NaN so missing values could be detected and processed.

13. Checking Missing Values
Code
print(df.isnull().sum())
Output
symboling             0
normalized-losses    41
make                  0
fuel-type             0
aspiration            0
num-of-doors          2
body-style            0
drive-wheels          0
engine-location       0
wheel-base            0
length                0
width                 0
height                0
curb-weight           0
engine-type           0
num-of-cylinders      0
engine-size           0
fuel-system            0
bore                  4
stroke                4
compression-ratio     0
horsepower            2
peak-rpm              2
city-mpg              0
highway-mpg           0
price                 4
Missing values were found in normalized-losses, num-of-doors, bore, stroke, horsepower, peak-rpm, and price.

14. Missing Value Percentage
Code
print((df.isnull().sum() / len(df)) * 100)
Output
normalized-losses    20.00000%
num-of-doors          0.97561%
bore                  1.95122%
stroke                1.95122%
horsepower            0.97561%
peak-rpm              0.97561%
price                 1.95122%
The percentage of missing values was calculated for each column.

15. Converting normalized-losses to Numeric
Code
df['normalized-losses'] = pd.to_numeric(
    df['normalized-losses'],
    errors='coerce'
)
Output
The normalized-losses column was converted from object to numeric format.

16. Checking Data Types
Code
print(df.dtypes)
Output
symboling              int64
normalized-losses    float64
make                  object
fuel-type             object
aspiration            object
num-of-doors           object
body-style             object
drive-wheels           object
engine-location        object
wheel-base            float64
length                float64
width                 float64
height                float64
curb-weight            int64
engine-type            object
num-of-cylinders       object
engine-size             int64
fuel-system            object
bore                   object
stroke                 object
compression-ratio     float64
horsepower             object
peak-rpm               object
city-mpg                int64
highway-mpg             int64
price                  object
17. Filling Missing normalized-losses by Body Style
Code
df['normalized-losses'] = df.groupby('body-style')[
    'normalized-losses'
].transform(
    lambda x: x.fillna(x.median())
)
Output
Missing normalized-loss values were filled using the median of the corresponding body-style group where a group median was available.

18. Filling Remaining normalized-losses Values
Code
df['normalized-losses'].fillna(
    df['normalized-losses'].median(),
    inplace=True
)
Output
The remaining missing values in normalized-losses were filled using the overall median.

The notebook displayed a Pandas FutureWarning about using inplace=True on a column. A recommended modern form is:

df['normalized-losses'] = df['normalized-losses'].fillna(
    df['normalized-losses'].median()
)
19. Checking Missing Values After Imputation
Code
print(df.isnull().sum())
Output
normalized-losses     0
num-of-doors          2
bore                  4
stroke                4
horsepower            2
peak-rpm              2
price                 4
The missing values in normalized-losses were handled. Missing values remained in other columns.

20. Creating Risk Category
Code
df['risk_category'] = df['symboling'].apply(
    lambda x: 'High Risk' if x >= 2
    else 'Medium Risk' if x >= 0
    else 'Low Risk'
)

print(df[['symboling', 'risk_category']].head())
Output
   symboling risk_category
0          3     High Risk
1          3     High Risk
2          1   Medium Risk
3          2     High Risk
4          2     High Risk
A new risk_category column was created based on the symboling value.

21. Creating Vehicle Type
Code
df['vehicle_type'] = df['body-style'].apply(
    lambda x: 'Passenger Vehicle'
    if x in ['sedan', 'hatchback', 'wagon']
    else 'Other Vehicle'
)

print(df[['body-style', 'vehicle_type']].head())
Output
    body-style       vehicle_type
0  convertible      Other Vehicle
1  convertible      Other Vehicle
2    hatchback  Passenger Vehicle
3        sedan  Passenger Vehicle
4        sedan  Passenger Vehicle
A new vehicle_type column was created by grouping sedan, hatchback, and wagon as Passenger Vehicle. Other body styles were categorized as Other Vehicle.

22. Grouping by Body Style
Code
body_summary = df.groupby('body-style').agg(
    Vehicle_Count=('make', 'count'),
    Average_Normalized_Losses=('normalized-losses', 'mean'),
    Average_Symboling=('symboling', 'mean')
)

print(body_summary.round(2))
Output
             Vehicle_Count  Average_Normalized_Losses  Average_Symboling
body-style
convertible              6                     138.00               2.83
hardtop                  8                     133.12               1.88
hatchback               70                     131.64               1.59
sedan                   96                     119.42               0.33
wagon                   25                      86.72              -0.16
The body-style summary shows vehicle counts, average normalized losses, and average symboling for each body style.

23. Grouping by Engine Location
Code
engine_summary = df.groupby('engine-location').agg(
    Vehicle_Count=('make', 'count'),
    Average_Normalized_Losses=('normalized-losses', 'mean'),
    Average_Symboling=('symboling', 'mean')
)

print(engine_summary.round(2))
Output
                 Vehicle_Count  Average_Normalized_Losses  Average_Symboling
engine-location
front                      202                     120.47                0.8
rear                         3                     135.33                3.0
The engine-location summary shows that most vehicles in the dataset have front-mounted engines.

24. Conclusion
EDA was performed on the Automobile dataset containing 205 records and 26 columns. The dataset was loaded and inspected using head, tail, shape, info, and data type functions.

The ? values were replaced with missing values. Missing value counts and percentages were calculated. The normalized-losses column was converted to numeric and its missing values were filled using body-style medians followed by the overall median.

Two new features, risk_category and vehicle_type, were created. Finally, group summaries were generated by body style and engine location.

Data cleaning note: The notebook does not yet impute or convert all remaining missing values. The missing values in num-of-doors, bore, stroke, horsepower, peak-rpm, and price are still present at the end of the shown notebook. No plots or cleaned CSV export are included in the notebook cells shown.
