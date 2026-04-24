# EXPERIMENT - 15

AIM: Data Normalization and Data Type Conversion

This Python program demonstrates data preprocessing techniques using libraries like Pandas and NumPy. 
The main objective is to prepare raw data for analysis by applying normalization on numerical data and encoding on categorical data.
Raw datasets often contain values in different scales and formats. 
If not processed properly, it can lead to incorrect analysis or poor model performance. 
Therefore, preprocessing ensures consistency, accuracy, and efficiency.


The program performs:

- Reading dataset

- Applying normalization techniques

- Converting categorical data into numeric form.

Explanation of Commands:

1. df = pd.read_csv("file_name.csv")

- Reads the CSV file and stores it in a DataFrame called df.

- DataFrame = table format (rows + columns).

2. df.head()
   
- Displays first 5 rows of the dataset.

3. df.info()
   
- Shows column names, data types, and missing values.

4. Min-Max Normalization
   
df['column'] = (df['column'] - df['column'].min()) / (df['column'].max() - df['column'].min())

- min() → smallest value in column
  
- max() → largest value
  
- Scales values between 0 and 1

5. Z-Score Normalization
   
df['column'] = (df['column'] - df['column'].mean()) / df['column'].std()

- mean() → average value
  
- std() → standard deviation
  
- Converts data into standard normal distribution.

6. Decimal Scaling
   
df['column'] = df['column'] / (10 ** j)

- Divides values by power of 10
  
- j is chosen so all values become small (like < 1)

  ENCODING COMMANDS:

7. Label Encoding
   
df['Gender'] = df['Gender'].map({'Male': 0, 'Female': 1})

- Converts categories into numbers

- Simple and memory efficient

8. One-Hot Encoding
   
pd.get_dummies(df, columns=['Payment_Method'])

- Creates new columns for each category

- Example: UPI, COD → separate columns


9. Dummy Encoding
    
pd.get_dummies(df, drop_first=True)

- Removes one column to avoid redundancy

- Prevents dummy variable trap

Other Useful Commands

1. df.describe()

Shows statistical summary (mean, min, max, etc.)

2. df.isnull().sum()

Checks missing values in each column

3. df.fillna(value)

Replaces missing values

CONCLUSION:

This program successfully applies normalization techniques to scale numerical data and encoding methods to convert categorical data into numerical form.
These preprocessing steps improve data quality and make it suitable for analysis and machine learning.

