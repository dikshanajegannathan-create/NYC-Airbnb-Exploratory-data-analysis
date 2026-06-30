```python
!pip install pandas scipy
```

    Requirement already satisfied: pandas in c:\users\diksh\anaconda3\lib\site-packages (2.3.3)
    Requirement already satisfied: scipy in c:\users\diksh\anaconda3\lib\site-packages (1.16.3)
    Requirement already satisfied: numpy>=1.26.0 in c:\users\diksh\anaconda3\lib\site-packages (from pandas) (2.3.5)
    Requirement already satisfied: python-dateutil>=2.8.2 in c:\users\diksh\anaconda3\lib\site-packages (from pandas) (2.9.0.post0)
    Requirement already satisfied: pytz>=2020.1 in c:\users\diksh\anaconda3\lib\site-packages (from pandas) (2025.2)
    Requirement already satisfied: tzdata>=2022.7 in c:\users\diksh\anaconda3\lib\site-packages (from pandas) (2025.2)
    Requirement already satisfied: six>=1.5 in c:\users\diksh\anaconda3\lib\site-packages (from python-dateutil>=2.8.2->pandas) (1.17.0)
    


```python
import os
print(os.getcwd())
```

       PassengerId  Survived  Pclass  \
    0            1         0       3   
    1            2         1       1   
    2            3         1       3   
    3            4         1       1   
    4            5         0       3   
    
                                                    Name     Sex   Age  SibSp  \
    0                            Braund, Mr. Owen Harris    male  22.0      1   
    1  Cumings, Mrs. John Bradley (Florence Briggs Th...  female  38.0      1   
    2                             Heikkinen, Miss. Laina  female  26.0      0   
    3       Futrelle, Mrs. Jacques Heath (Lily May Peel)  female  35.0      1   
    4                           Allen, Mr. William Henry    male  35.0      0   
    
       Parch            Ticket     Fare Cabin Embarked  
    0      0         A/5 21171   7.2500   NaN        S  
    1      0          PC 17599  71.2833   C85        C  
    2      0  STON/O2. 3101282   7.9250   NaN        S  
    3      0            113803  53.1000  C123        S  
    4      0            373450   8.0500   NaN        S  
    


```python
import pandas as pd
import numpy as np
from scipy import stats
df = pd.read_csv(r'C:\Users\Diksh\Downloads\titanic\train.csv')   
column = 'Age'
data = df[column].dropna()          
print('=== STATISTICS FOR:', column, '===')
print()
print('Mean            :', round(data.mean(), 2))
print('Median          :', round(data.median(), 2))
mode_result = data.mode()
print('Mode            :', mode_result.values)
print('Std Deviation   :', round(data.std(), 2))
print()
print('=== CORRELATION MATRIX ===')
print(df.corr(numeric_only=True).round(2))
print()
print('=== OUTLIERS ===')
Q1 = data.quantile(0.25)
Q3 = data.quantile(0.75)
IQR = Q3 - Q1
lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR
outliers = data[(data < lower) | (data > upper)]
if len(outliers) == 0:
    print('No outliers found!')
else:
    print(f'Found {len(outliers)} outlier(s):', outliers.values)
```

    === STATISTICS FOR: Age ===
    
    Mean            : 29.7
    Median          : 28.0
    Mode            : [24.]
    Std Deviation   : 14.53
    
    === CORRELATION MATRIX ===
                 PassengerId  Survived  Pclass   Age  SibSp  Parch  Fare
    PassengerId         1.00     -0.01   -0.04  0.04  -0.06  -0.00  0.01
    Survived           -0.01      1.00   -0.34 -0.08  -0.04   0.08  0.26
    Pclass             -0.04     -0.34    1.00 -0.37   0.08   0.02 -0.55
    Age                 0.04     -0.08   -0.37  1.00  -0.31  -0.19  0.10
    SibSp              -0.06     -0.04    0.08 -0.31   1.00   0.41  0.16
    Parch              -0.00      0.08    0.02 -0.19   0.41   1.00  0.22
    Fare                0.01      0.26   -0.55  0.10   0.16   0.22  1.00
    
    === OUTLIERS ===
    Found 11 outlier(s): [66.  65.  71.  70.5 65.  65.  71.  80.  70.  70.  74. ]
    


```python
x="5"
y="10"
print(x+y)
```

    510
    


```python
student_name="reena"
student_id="101"
print(student_name)
print(student_id)
```

    reena
    101
    


```python
x="ariana grandae"
def myfunc():
    x=" marvelous"
    print("she is"+x)
    
myfunc()
print("she is" + x)
    

```

    she is marvelous
    she isariana grandae
    


```python

x=5
y=3.14
z="Hello"
w=["water","man","key"]
print(type(x))
print(type(y))
print(type(z))
print(type(w))
```

    <class 'int'>
    <class 'float'>
    <class 'str'>
    <class 'list'>
    


```python
age = 50

if age < 13:
  print("You are a child")
elif age < 20:
  print("You are a teenager")
elif age < 65:
  print("You are an adult")
elif age >= 65:
  print("You are a senior")
```

    You are an adult
    


```python
a = 200
b = 33
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
else:
  print("a is greater than b")
```

    a is greater than b
    


```python
#casting
x=int("5")
y=float("5")
z=str("apple")
w=bool("true")
print(x)
print(y)
print(z)
print(w)
```

    5
    5.0
    apple
    True
    


```python
#simple calculator
num1 = float(input("Enter first number: "))
op = input("Enter operator (+, -, *, /): ")
num2 = float(input("Enter second number: "))

result = 0

if op == "+":
    result += num1 + num2
elif op == "-":
    result += num1 - num2
elif op == "*":
    result += num1 * num2
elif op == "/" and num2 != 0:
    result += num1 / num2
else:
    print("Invalid operator or division by zero!")
    exit()

print(f"Result: {num1} {op} {num2} = {result}")
```

    Enter first number:  5.0
    Enter operator (+, -, *, /):  *
    Enter second number:  2.5
    

    Result: 5.0 * 2.5 = 12.5
    


```python
import pandas
student_dataset = {
  'stu_name': ["joe", "ken", "john"],
  'stu_marks': [67, 87, 92]
}
myvar = pandas.DataFrame(student_dataset)
print(myvar)
```

      stu_name  stu_marks
    0      joe         67
    1      ken         87
    2     john         92
    


```python
#pandas series
import pandas as pd
s = pd.Series([5, 10, 15, 20])
print(s)
```

    0     5
    1    10
    2    15
    3    20
    dtype: int64
    


```python
#dataframe of pandas
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21]
}
df = pd.DataFrame(data)
print(df)
```

      Name  Age
    0  Ram   20
    1  Sam   21
    


```python
import os
print(os.getcwd())
```

    C:\Users\Diksh
    


```python
#reading data in excel form
import pandas as pd
df = pd.read_excel(r'C:\Users\Diksh\Downloads\datascience.xlsx')
print(df.head())
```

      Name  Age
    0  Ram   25
    1  Joe   26
    2  Sam   27
    


```python
#readind data in csv form
import pandas as pd
df = pd.read_csv(r'C:\Users\Diksh\Downloads\csv data.csv')
print(df.head())
```

      Name  Age
    0  Ram   25
    1  Joe   26
    2  Sam   27
    


```python
#filtering based on condition
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
new_data=df[(df["Age"]==20) & (df["Marks"]>90)]
print(new_data)
```

      Name  Age  Marks
    0  Ram   20     95
    


```python
#sort in descending order
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.sort_values("Marks",ascending=False)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Age</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ram</td>
      <td>20</td>
      <td>95</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Sam</td>
      <td>21</td>
      <td>80</td>
    </tr>
  </tbody>
</table>
</div>




```python
#sort in descending order 
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.sort_values("Name",ascending=False)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Age</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1</th>
      <td>Sam</td>
      <td>21</td>
      <td>80</td>
    </tr>
    <tr>
      <th>0</th>
      <td>Ram</td>
      <td>20</td>
      <td>95</td>
    </tr>
  </tbody>
</table>
</div>




```python
#adding new column
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df["city"]=["chennai","theni"]
print(df)

```

      Name  Age  Marks     city
    0  Ram   20     95  chennai
    1  Sam   21     80    theni
    


```python
#removing existing or unwanted column
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.drop("Marks",axis=1)
print(df)
```

      Name  Age  Marks
    0  Ram   20     95
    1  Sam   21     80
    


```python
#rename column 
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.rename(columns={"Age":"Student_Age"})
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Student_Age</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ram</td>
      <td>20</td>
      <td>95</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Sam</td>
      <td>21</td>
      <td>80</td>
    </tr>
  </tbody>
</table>
</div>




```python
#rename index
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.index=["stu_1","stu_2"]
print(df)
```

          Name  Age  Marks
    stu_1  Ram   20     95
    stu_2  Sam   21     80
    


```python
#string operation [upper(),lower(),len()]
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df["Name"].str.upper()
```




    0    RAM
    1    SAM
    Name: Name, dtype: object




```python
#aggregate functions[min(),max(),mean(),sum()]
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df["Marks"].mean()

```




    np.float64(87.5)




```python
#sum()
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df["Marks"].sum()
```




    np.int64(175)




```python
#min()
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df["Marks"].min()
```




    80




```python
#workin with date and time
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80],
    "Date":["15/6/2026","16/6/2026"]
}
df["Date"] = pd.to_datetime(df["Date"])
print(df)
```

      Name  Age  Marks       Date
    0  Ram   20     95 2026-06-15
    1  Sam   21     80 2026-06-16
    


```python
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks": [95, 80],
    "Date": ["15/6/2026", "16/6/2026"]
}
df = pd.DataFrame(data)
df["Date"] = pd.to_datetime(df["Date"], dayfirst=True)
df["Year"] = df["Date"].dt.year
df["Date"].dt.year
print(df)

```

      Name  Age  Marks       Date  Year
    0  Ram   20     95 2026-06-15  2026
    1  Sam   21     80 2026-06-16  2026
    


```python
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.isnull()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Age</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
    </tr>
    <tr>
      <th>1</th>
      <td>False</td>
      <td>False</td>
      <td>False</td>
    </tr>
  </tbody>
</table>
</div>




```python
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.dropna()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Age</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ram</td>
      <td>20</td>
      <td>95</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Sam</td>
      <td>21</td>
      <td>80</td>
    </tr>
  </tbody>
</table>
</div>




```python
#method chaining
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "Age": [20, 21],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
df.dropna().sort_values("Age")
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>Age</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Ram</td>
      <td>20</td>
      <td>95</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Sam</td>
      <td>21</td>
      <td>80</td>
    </tr>
  </tbody>
</table>
</div>




```python
import pandas as pd
data = {
    "Name": ["Ram", "Sam"],
    "subject":["math","science"],
    "Marks":[95,80]
}
df = pd.DataFrame(data)
pd.pivot_table(
    df,
    values="Marks",
    index="Name",
    columns="subject"
)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>subject</th>
      <th>math</th>
      <th>science</th>
    </tr>
    <tr>
      <th>Name</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Ram</th>
      <td>95.0</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>Sam</th>
      <td>NaN</td>
      <td>80.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
#Python List and NumPy Array
import numpy as np
list = [1, 2, 3]
array = np.array([1, 2, 3])
print(list)
print(array)
```

    [1, 2, 3]
    [1 2 3]
    


```python
import numpy as np
array = np.array([1, 2, 3])
print("average:",np.mean(array))
```

    average: 2.0
    


```python
#shape and size of an array
import numpy as np
arr = np.array([[1, 2, 3],
                [4, 5, 6]])
print(arr.shape)
print(arr.size)
```

    (2, 3)
    6
    


```python
#Reshape a NumPy array
import numpy as np
arr = np.array([1, 2, 3, 4, 5, 6,7,8,9])
new_arr = arr.reshape(3, 3)
print(new_arr)
```

    [[1 2 3]
     [4 5 6]
     [7 8 9]]
    


```python
#Broadcasting with different-sized arrays
a = np.array([[1, 2],
              [3, 4]])
b = np.array([10, 20])
print(a * b)
```

    [[10 40]
     [30 80]]
    


```python
#Combining 1D with 2D Array
import numpy as np
a = np.array([[1, 2],
              [3, 4]])
b = np.array([10, 20])
print(a + b)
```

    [[11 22]
     [13 24]]
    


```python
#mean,median,std deviation
import numpy as np
arr = np.array([10, 20, 30, 40, 50])
print("Mean:", np.mean(arr))
print("Median:", np.median(arr))
print("STD:", np.std(arr))
```

    Mean: 30.0
    Median: 30.0
    STD: 14.142135623730951
    


```python
#Access Elements of an Array
import numpy as np
arr = np.array([10, 20, 30, 40])
print(arr[0])
print(arr[2])
```

    10
    30
    


```python
#Create 3×3 matrix filled with 0
import numpy as np
a = np.zeros((3, 3))
print(a)
```

    [[0. 0. 0.]
     [0. 0. 0.]
     [0. 0. 0.]]
    


```python
import numpy as np
b = np.ones((4, 4))
print(b)
```

    [[1. 1. 1. 1.]
     [1. 1. 1. 1.]
     [1. 1. 1. 1.]
     [1. 1. 1. 1.]]
    


```python
import numpy as np
a = np.array([[1, 2],
              [3, 4]])
b = np.array([[5, 6],
              [7, 8]])
print("Add:")
print(a + b)
print("Subtract:")
print(a - b)
print("Multiply:")
print(a * b)
```

    Add:
    [[ 6  8]
     [10 12]]
    Subtract:
    [[-4 -4]
     [-4 -4]]
    Multiply:
    [[ 5 12]
     [21 32]]
    


```python
#reverse an array without using lopops
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
print(arr[::-1])
```

    [5 4 3 2 1]
    


```python
import matplotlib
print(matplotlib.__version__)
```

    3.10.6
    


```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Load Titanic Dataset
df = pd.read_csv(r'C:\Users\Diksh\Downloads\titanic\train.csv')

# Display first 5 rows
print("First 5 Rows:")
print(df.head())

# Dataset Information
print("\nDataset Information:")
print(df.info())

# Statistical Summary
print("\nStatistical Summary:")
print(df.describe())

# Missing Values
print("\nMissing Values:")
print(df.isnull().sum())

# Mean, Median, Mode, Standard Deviation of Age
print("\nAge Statistics:")
print("Mean Age:", df['Age'].mean())
print("Median Age:", df['Age'].median())
print("Mode Age:", df['Age'].mode()[0])
print("Standard Deviation of Age:", df['Age'].std())

# Survival Count
print("\nSurvival Count:")
print(df['Survived'].value_counts())

# Gender Count
print("\nGender Distribution:")
print(df['Sex'].value_counts())

# Survival Distribution Graph
plt.figure(figsize=(5, 4))
df['Survived'].value_counts().plot(kind='bar')
plt.title("Survival Count")
plt.xlabel("Survived (0=No, 1=Yes)")
plt.ylabel("Number of Passengers")
plt.show()

# Age Distribution Histogram
plt.figure(figsize=(5, 4))
df['Age'].hist(bins=10)
plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
```

    First 5 Rows:
       PassengerId  Survived  Pclass  \
    0            1         0       3   
    1            2         1       1   
    2            3         1       3   
    3            4         1       1   
    4            5         0       3   
    
                                                    Name     Sex   Age  SibSp  \
    0                            Braund, Mr. Owen Harris    male  22.0      1   
    1  Cumings, Mrs. John Bradley (Florence Briggs Th...  female  38.0      1   
    2                             Heikkinen, Miss. Laina  female  26.0      0   
    3       Futrelle, Mrs. Jacques Heath (Lily May Peel)  female  35.0      1   
    4                           Allen, Mr. William Henry    male  35.0      0   
    
       Parch            Ticket     Fare Cabin Embarked  
    0      0         A/5 21171   7.2500   NaN        S  
    1      0          PC 17599  71.2833   C85        C  
    2      0  STON/O2. 3101282   7.9250   NaN        S  
    3      0            113803  53.1000  C123        S  
    4      0            373450   8.0500   NaN        S  
    
    Dataset Information:
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 891 entries, 0 to 890
    Data columns (total 12 columns):
     #   Column       Non-Null Count  Dtype  
    ---  ------       --------------  -----  
     0   PassengerId  891 non-null    int64  
     1   Survived     891 non-null    int64  
     2   Pclass       891 non-null    int64  
     3   Name         891 non-null    object 
     4   Sex          891 non-null    object 
     5   Age          714 non-null    float64
     6   SibSp        891 non-null    int64  
     7   Parch        891 non-null    int64  
     8   Ticket       891 non-null    object 
     9   Fare         891 non-null    float64
     10  Cabin        204 non-null    object 
     11  Embarked     889 non-null    object 
    dtypes: float64(2), int64(5), object(5)
    memory usage: 83.7+ KB
    None
    
    Statistical Summary:
           PassengerId    Survived      Pclass         Age       SibSp  \
    count   891.000000  891.000000  891.000000  714.000000  891.000000   
    mean    446.000000    0.383838    2.308642   29.699118    0.523008   
    std     257.353842    0.486592    0.836071   14.526497    1.102743   
    min       1.000000    0.000000    1.000000    0.420000    0.000000   
    25%     223.500000    0.000000    2.000000   20.125000    0.000000   
    50%     446.000000    0.000000    3.000000   28.000000    0.000000   
    75%     668.500000    1.000000    3.000000   38.000000    1.000000   
    max     891.000000    1.000000    3.000000   80.000000    8.000000   
    
                Parch        Fare  
    count  891.000000  891.000000  
    mean     0.381594   32.204208  
    std      0.806057   49.693429  
    min      0.000000    0.000000  
    25%      0.000000    7.910400  
    50%      0.000000   14.454200  
    75%      0.000000   31.000000  
    max      6.000000  512.329200  
    
    Missing Values:
    PassengerId      0
    Survived         0
    Pclass           0
    Name             0
    Sex              0
    Age            177
    SibSp            0
    Parch            0
    Ticket           0
    Fare             0
    Cabin          687
    Embarked         2
    dtype: int64
    
    Age Statistics:
    Mean Age: 29.69911764705882
    Median Age: 28.0
    Mode Age: 24.0
    Standard Deviation of Age: 14.526497332334044
    
    Survival Count:
    Survived
    0    549
    1    342
    Name: count, dtype: int64
    
    Gender Distribution:
    Sex
    male      577
    female    314
    Name: count, dtype: int64
    


    
![png](output_47_1.png)
    



    
![png](output_47_2.png)
    



```python
import matplotlib.pyplot as plt
x = [1, 2, 3]
y = [2, 4, 6]
plt.plot(x, y)
plt.show()

```


    
![png](output_48_0.png)
    



```python
import matplotlib.pyplot as plt
plt.figure()     
plt.plot([1, 2, 3])
plt.show()
```


    
![png](output_49_0.png)
    



```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
df = pd.read_csv(r'C:\Users\Diksh\Downloads\newyork.csv')
print(df.head())
print(df.info())
print(df.isnull().sum())
df["reviews_per_month"] = df["reviews_per_month"].fillna(0)
df = df.drop_duplicates()
q1 = df["price"].quantile(0.25)
q3 = df["price"].quantile(0.75)
iqr = q3 - q1
df = df[(df["price"] >= q1 - 1.5*iqr) &
        (df["price"] <= q3 + 1.5*iqr)]
print(df.groupby("neighbourhood_group")["price"].mean().sort_values(ascending=False))
print(df.groupby("room_type")["price"].mean())
print(df.groupby("neighbourhood_group")["availability_365"].mean())
print(df[["number_of_reviews", "price"]].corr())
sns.histplot(df["price"], bins=30)
plt.title("Price Distribution")
plt.show()
sns.barplot(
    x="neighbourhood_group",
    y="price",
    data=df)
plt.title("Neighbourhood vs Price")
plt.show()
sns.heatmap(df.corr(numeric_only=True),
            annot=True,
            cmap="coolwarm")
plt.show()
sns.scatterplot(
    x="number_of_reviews",
    y="price",
    data=df
)
plt.title("Reviews vs Price")
plt.show()
```

         id                                              name  host_id  \
    0  2539                Clean & quiet apt home by the park     2787   
    1  2595                             Skylit Midtown Castle     2845   
    2  3647               THE VILLAGE OF HARLEM....NEW YORK !     4632   
    3  3831                   Cozy Entire Floor of Brownstone     4869   
    4  5022  Entire Apt: Spacious Studio/Loft by central park     7192   
    
         host_name neighbourhood_group neighbourhood  latitude  longitude  \
    0         John            Brooklyn    Kensington  40.64749  -73.97237   
    1     Jennifer           Manhattan       Midtown  40.75362  -73.98377   
    2    Elisabeth           Manhattan        Harlem  40.80902  -73.94190   
    3  LisaRoxanne            Brooklyn  Clinton Hill  40.68514  -73.95976   
    4        Laura           Manhattan   East Harlem  40.79851  -73.94399   
    
             room_type  price  minimum_nights  number_of_reviews last_review  \
    0     Private room    149               1                  9  19-10-2018   
    1  Entire home/apt    225               1                 45  21-05-2019   
    2     Private room    150               3                  0         NaN   
    3  Entire home/apt     89               1                270  05-07-2019   
    4  Entire home/apt     80              10                  9  19-11-2018   
    
       reviews_per_month  calculated_host_listings_count  availability_365  
    0               0.21                               6               365  
    1               0.38                               2               355  
    2                NaN                               1               365  
    3               4.64                               1               194  
    4               0.10                               1                 0  
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 48895 entries, 0 to 48894
    Data columns (total 16 columns):
     #   Column                          Non-Null Count  Dtype  
    ---  ------                          --------------  -----  
     0   id                              48895 non-null  int64  
     1   name                            48879 non-null  object 
     2   host_id                         48895 non-null  int64  
     3   host_name                       48874 non-null  object 
     4   neighbourhood_group             48895 non-null  object 
     5   neighbourhood                   48895 non-null  object 
     6   latitude                        48895 non-null  float64
     7   longitude                       48895 non-null  float64
     8   room_type                       48895 non-null  object 
     9   price                           48895 non-null  int64  
     10  minimum_nights                  48895 non-null  int64  
     11  number_of_reviews               48895 non-null  int64  
     12  last_review                     38843 non-null  object 
     13  reviews_per_month               38843 non-null  float64
     14  calculated_host_listings_count  48895 non-null  int64  
     15  availability_365                48895 non-null  int64  
    dtypes: float64(3), int64(7), object(6)
    memory usage: 6.0+ MB
    None
    id                                    0
    name                                 16
    host_id                               0
    host_name                            21
    neighbourhood_group                   0
    neighbourhood                         0
    latitude                              0
    longitude                             0
    room_type                             0
    price                                 0
    minimum_nights                        0
    number_of_reviews                     0
    last_review                       10052
    reviews_per_month                 10052
    calculated_host_listings_count        0
    availability_365                      0
    dtype: int64
    neighbourhood_group
    Manhattan        145.952835
    Brooklyn         105.699614
    Staten Island     89.235616
    Queens            88.904437
    Bronx             77.365421
    Name: price, dtype: float64
    room_type
    Entire home/apt    162.527096
    Private room        79.018503
    Shared room         59.293497
    Name: price, dtype: float64
    neighbourhood_group
    Bronx            164.564486
    Brooklyn          98.500644
    Manhattan        105.884138
    Queens           143.019041
    Staten Island    199.893151
    Name: availability_365, dtype: float64
                       number_of_reviews    price
    number_of_reviews            1.00000 -0.02769
    price                       -0.02769  1.00000
    


    
![png](output_50_1.png)
    



    
![png](output_50_2.png)
    



    
![png](output_50_3.png)
    



    
![png](output_50_4.png)
    



```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv(r'C:\Users\Diksh\Downloads\raw_titles.csv')
print(df.head())
print(df.info())
print("Shape:", df.shape)
print(df.isnull().sum())
df = df.dropna(subset=['imdb_score'])
genre_rating = df.groupby('genres')['imdb_score'].mean().sort_values(ascending=False)
print("\nAverage IMDb Score by Genre")
print(genre_rating.head(10))
genre_rating.head(10).plot(kind='bar', figsize=(10,5))
plt.title("Top Genres by Average IMDb Score")
plt.xlabel("Genres")
plt.ylabel("IMDb Score")
plt.xticks(rotation=90)
plt.show()
year_rating = df.groupby('release_year')['imdb_score'].mean()
year_rating.plot(figsize=(10,5))
plt.title("Average IMDb Score by Release Year")
plt.xlabel("Release Year")
plt.ylabel("IMDb Score")
plt.show()
top_movies = df.sort_values(by='imdb_score', ascending=False)
print("\nTop 10 Movies")
print(top_movies[['title','genres','imdb_score']].head(10))
recommended = df[df['imdb_score'] >= 8]
print("\nRecommended Movies (IMDb Score >= 8)")
print(recommended[['title','genres','imdb_score']].head(20))
plt.figure(figsize=(8,5))
plt.scatter(df['imdb_votes'], df['imdb_score'])
plt.title("IMDb Votes vs IMDb Score")
plt.xlabel("IMDb Votes")
plt.ylabel("IMDb Score")
plt.show()
print(df[['runtime','imdb_score','imdb_votes']].corr())
```

       index        id                                title   type  release_year  \
    0      0  ts300399  Five Came Back: The Reference Films   SHOW          1945   
    1      1   tm84618                          Taxi Driver  MOVIE          1976   
    2      2  tm127384      Monty Python and the Holy Grail  MOVIE          1975   
    3      3   tm70993                        Life of Brian  MOVIE          1979   
    4      4  tm190788                         The Exorcist  MOVIE          1973   
    
      age_certification  runtime                 genres production_countries  \
    0             TV-MA       48      ['documentation']               ['US']   
    1                 R      113     ['crime', 'drama']               ['US']   
    2                PG       91  ['comedy', 'fantasy']               ['GB']   
    3                 R       94             ['comedy']               ['GB']   
    4                 R      133             ['horror']               ['US']   
    
       seasons    imdb_id  imdb_score  imdb_votes  
    0      1.0        NaN         NaN         NaN  
    1      NaN  tt0075314         8.3    795222.0  
    2      NaN  tt0071853         8.2    530877.0  
    3      NaN  tt0079470         8.0    392419.0  
    4      NaN  tt0070047         8.1    391942.0  
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 5806 entries, 0 to 5805
    Data columns (total 13 columns):
     #   Column                Non-Null Count  Dtype  
    ---  ------                --------------  -----  
     0   index                 5806 non-null   int64  
     1   id                    5806 non-null   object 
     2   title                 5805 non-null   object 
     3   type                  5806 non-null   object 
     4   release_year          5806 non-null   int64  
     5   age_certification     3196 non-null   object 
     6   runtime               5806 non-null   int64  
     7   genres                5806 non-null   object 
     8   production_countries  5806 non-null   object 
     9   seasons               2047 non-null   float64
     10  imdb_id               5362 non-null   object 
     11  imdb_score            5283 non-null   float64
     12  imdb_votes            5267 non-null   float64
    dtypes: float64(3), int64(3), object(7)
    memory usage: 589.8+ KB
    None
    Shape: (5806, 13)
    index                      0
    id                         0
    title                      1
    type                       0
    release_year               0
    age_certification       2610
    runtime                    0
    genres                     0
    production_countries       0
    seasons                 3759
    imdb_id                  444
    imdb_score               523
    imdb_votes               539
    dtype: int64
    
    Average IMDb Score by Genre
    genres
    ['scifi', 'family', 'fantasy', 'animation', 'action']                                        9.3
    ['drama', 'action', 'comedy', 'crime', 'animation', 'documentation', 'family', 'fantasy']    9.0
    ['scifi', 'animation', 'crime', 'drama', 'fantasy', 'thriller']                              9.0
    ['scifi', 'action', 'drama', 'fantasy', 'horror', 'animation']                               9.0
    ['western', 'action', 'scifi', 'thriller', 'animation', 'comedy', 'drama']                   8.9
    ['action', 'comedy', 'romance', 'drama', 'fantasy', 'horror']                                8.8
    ['family', 'comedy', 'animation']                                                            8.8
    ['action', 'comedy', 'animation', 'drama', 'fantasy']                                        8.8
    ['scifi', 'music', 'thriller', 'action']                                                     8.8
    ['comedy', 'drama', 'music', 'reality']                                                      8.7
    Name: imdb_score, dtype: float64
    


    
![png](output_51_1.png)
    



    
![png](output_51_2.png)
    


    
    Top 10 Movies
                               title  \
    656                     Khawatir   
    2927                    #ABtalks   
    243                 Breaking Bad   
    3320                  Our Planet   
    3827                Kota Factory   
    259   Avatar: The Last Airbender   
    1422                  Reply 1988   
    2057                   My Mister   
    5059         Who Rules The World   
    3196              The Last Dance   
    
                                                     genres  imdb_score  
    656                                         ['reality']         9.6  
    2927                                                 []         9.6  
    243                      ['drama', 'thriller', 'crime']         9.5  
    3320                                  ['documentation']         9.3  
    3827                                ['drama', 'comedy']         9.3  
    259   ['scifi', 'family', 'fantasy', 'animation', 'a...         9.3  
    1422           ['comedy', 'drama', 'family', 'romance']         9.2  
    2057                                ['drama', 'family']         9.2  
    5059                    ['drama', 'fantasy', 'romance']         9.2  
    3196              ['documentation', 'history', 'sport']         9.1  
    
    Recommended Movies (IMDb Score >= 8)
                                                     title  \
    1                                          Taxi Driver   
    2                      Monty Python and the Holy Grail   
    3                                        Life of Brian   
    4                                         The Exorcist   
    5                         Monty Python's Flying Circus   
    13                      Richard Pryor: Live in Concert   
    25                                      No Longer Kids   
    29                    Monty Python's Fliegender Zirkus   
    47                                            Seinfeld   
    48                                         Stand by Me   
    49                         Once Upon a Time in America   
    52                                   Full Metal Jacket   
    75                              Waiting for the Hearse   
    78   Parrot Sketch Not Included: Twenty Years of Mo...   
    85                                      Bye Bye London   
    106                                      Stargate SG-1   
    108                                       Forrest Gump   
    110                                          One Piece   
    111                                Saving Private Ryan   
    112                                       Cowboy Bebop   
    
                                                    genres  imdb_score  
    1                                   ['crime', 'drama']         8.3  
    2                                ['comedy', 'fantasy']         8.2  
    3                                           ['comedy']         8.0  
    4                                           ['horror']         8.1  
    5                               ['comedy', 'european']         8.8  
    13                         ['comedy', 'documentation']         8.1  
    25                                 ['comedy', 'drama']         9.0  
    29                                          ['comedy']         8.1  
    47                                          ['comedy']         8.9  
    48                                           ['drama']         8.1  
    49                      ['drama', 'crime', 'european']         8.3  
    52                                    ['drama', 'war']         8.3  
    75                                          ['comedy']         8.0  
    78                                          ['comedy']         8.1  
    85                                 ['comedy', 'drama']         8.7  
    106                       ['scifi', 'drama', 'action']         8.4  
    108                     ['drama', 'romance', 'comedy']         8.8  
    110  ['action', 'comedy', 'animation', 'drama', 'fa...         8.8  
    111                                   ['drama', 'war']         8.6  
    112  ['western', 'action', 'scifi', 'thriller', 'an...         8.9  
    


    
![png](output_51_4.png)
    


                 runtime  imdb_score  imdb_votes
    runtime     1.000000   -0.159297    0.138610
    imdb_score -0.159297    1.000000    0.189954
    imdb_votes  0.138610    0.189954    1.000000
    


```python

```


```python

```
