# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
data = {
    'Student': ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
    'Marks': [85, 90, 78, 92, 65, 88, 75, 95],
    'Study_Hours': [5, 6, 4, 7, 3, 6, 4, 8],
    'Attendance': [90, 95, 85, 98, 75, 92, 80, 96]
}

df = pd.DataFrame(data)

print("Sample Dataset:")
print(df)
```
<img width="402" height="126" alt="image" src="https://github.com/user-attachments/assets/36f0f93a-5172-4bac-b182-9b3f2578beeb" />

```
plt.figure(figsize=(7, 5))
plt.plot(df['Student'], df['Marks'], marker='o')
plt.title('Student Marks - Line Plot')
plt.xlabel('Students')
plt.ylabel('Marks')
plt.grid(True)
plt.show()
```
<img width="496" height="326" alt="image" src="https://github.com/user-attachments/assets/c6ad3bbd-697e-44fa-aaef-bcd71739fd8b" />

```
plt.figure(figsize=(7, 5))
plt.bar(df['Student'], df['Marks'], color='skyblue')
plt.title('Student Marks - Bar Chart')
plt.xlabel('Students')
plt.ylabel('Marks')
plt.show()
```
<img width="510" height="328" alt="image" src="https://github.com/user-attachments/assets/e56fd73e-0ea7-4000-8b70-046b017a0bad" />

```
plt.figure(figsize=(7, 5))
plt.scatter(df['Study_Hours'], df['Marks'], color='green')
plt.title('Study Hours vs Marks')
plt.xlabel('Study Hours')
plt.ylabel('Marks')
plt.show()
```
<img width="472" height="322" alt="image" src="https://github.com/user-attachments/assets/c965f1dc-95d7-4bf1-978a-067326fb288a" />

```
plt.figure(figsize=(7, 5))
plt.hist(df['Marks'], bins=5, color='orange', edgecolor='black')
plt.title('Distribution of Marks')
plt.xlabel('Marks')
plt.ylabel('Frequency')
plt.show()
```
<img width="510" height="323" alt="image" src="https://github.com/user-attachments/assets/712e9868-ae97-40fb-89ff-50392cf043a7" />

```
plt.figure(figsize=(7, 5))
plt.pie(df['Marks'], labels=df['Student'], autopct='%1.1f%%')
plt.title('Student Marks - Pie Chart')
plt.show()
```
<img width="357" height="297" alt="image" src="https://github.com/user-attachments/assets/4b4a45e0-02e4-4636-be2f-9fced245eba6" />

```
plt.figure(figsize=(7, 5))
plt.boxplot(df['Marks'])
plt.title('Student Marks - Box Plot')
plt.ylabel('Marks')
plt.show()
```
<img width="486" height="318" alt="image" src="https://github.com/user-attachments/assets/7b83d98c-2a63-440d-b230-731ab2b6f69b" />

```
plt.figure(figsize=(7, 5))
sns.heatmap(df[['Marks', 'Study_Hours', 'Attendance']].corr(),
            annot=True, cmap='coolwarm')
plt.title('Correlation Heatmap')
plt.show()
```
<img width="425" height="308" alt="image" src="https://github.com/user-attachments/assets/850cba5c-f610-4060-a5ff-31962e0447cf" />

# Summary:
This program uses Pandas, Matplotlib and Seaborn libraries to create a sample student dataset containing student names, marks, study hours and attendance. It uses different data visualization techniques such as Line Plot to show changes in students' marks, Bar Chart to compare their marks, Scatter Plot to identify the relationship between study hours and marks, Histogram to display the distribution of marks, Pie Chart to represent the percentage of marks, and Box Plot to identify the median, data spread and outliers. A Heatmap is used to show the correlation between marks, study hours and attendance. Pandas is used to create and manage the dataset, Matplotlib is used to draw graphs, and Seaborn is used to create the heatmap. These visualizations help us understand and compare student performance easily. I do not use other graphs because the selected visualizations are sufficient to analyze this dataset and present the required information clearly.

# Result:
 Thus,The Data Visualization using matplot python library for the given datas is successfully executed.
