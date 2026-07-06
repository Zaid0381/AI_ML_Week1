1: Load the Dataset
In this step, the dataset was loaded using the Pandas library. The first few rows were displayed to understand the structure of the dataset and its columns.

2: Explore the Dataset
The dataset was examined by checking its shape, data types, missing values, and duplicate rows. This helped identify any data quality issues before cleaning.

3: Handle Missing Values
Missing values in the categorical columns were filled using the mode (most frequent value). This method preserved the dataset without removing any rows.

4: Verify Data Types
The data types were verified after cleaning. All numerical columns were stored as integers, and all categorical columns were stored as objects, so no data type conversion was required.

5: Generate Summary Statistics
Summary statistics were generated for numerical columns using `describe()`, while `value_counts()` was used for categorical columns to examine the frequency of each category.

6: Histogram Visualization
A histogram was created to visualize the distribution of students' exam scores.

7: Bar Chart Visualization
A bar chart was created to compare the frequency of each teacher quality category.

DATASET Link : Student Performance Factors
'https://www.kaggle.com/datasets/lainguyn123/student-performance-factors'