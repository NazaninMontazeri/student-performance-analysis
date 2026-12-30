# 🎓 Student Performance and Learning Behavior Analysis
An Exploratory Data Analysis (EDA) project focused on understanding student academic performance and learning behavior using Python. This project explores study habits, educational resources, motivation, attendance, and other student characteristics to identify patterns and relationships associated with exam performance.

The analysis includes data quality assessment, data cleaning, descriptive statistics, data visualization, group comparisons, correlation analysis, and statistical hypothesis testing.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset Description](#-dataset-description)
- [Project Objectives](#-project-objectives)
- [Analysis Features](#-analysis-features)
- [Data Cleaning and Preparation](#-data-cleaning-and-preparation)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Statistical Analysis](#-statistical-analysis)
- [Key Findings](#-key-findings)
- [Technologies Used](#️-technologies-used)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Conclusion](#-conclusion)
- [Author](#-author)

---

## 📌 Project Overview

Student performance can be influenced by different learning habits, educational conditions, and personal characteristics.

The purpose of this project is to explore student-related data and investigate how different factors relate to academic performance.

Using Python and data analysis libraries, the dataset was examined to identify patterns, compare student groups, and evaluate selected relationships through statistical methods.

The project follows a structured Exploratory Data Analysis (EDA) workflow, from initial data inspection to final findings.

## 📊 Dataset Description

**Dataset:** Student Performance and Learning Behavior Dataset

**File:** `student_performance.csv`

**Initial Dataset Size:**
- Records: 14,003
- Features: 16

The dataset contains information about different aspects of student learning and academic performance.

### Dataset Features

| Feature | Description |
|---|---|
| StudyHours | Daily study hours |
| Attendance | Student attendance |
| Resources | Availability of educational resources |
| Extracurricular | Participation in extracurricular activities |
| Motivation | Student motivation level |
| Internet | Internet access |
| Gender | Student gender |
| Age | Student age |
| LearningStyle | Learning style category |
| OnlineCourses | Participation in online courses |
| Discussions | Participation in discussions |
| AssignmentCompletion | Assignment completion |
| ExamScore | Exam score |
| EduTech | Educational technology usage |
| StressLevel | Stress level category |
| FinalGrade | Final grade category |

## 🎯 Project Objectives

The main objectives of this project are:

- Understand the structure and characteristics of the dataset.
- Assess data quality and identify potential issues.
- Clean and prepare the data for analysis.
- Explore distributions and patterns in student characteristics.
- Compare exam performance across different student groups.
- Investigate relationships between learning-related variables and exam scores.
- Apply statistical tests to evaluate selected differences and associations.
- Present meaningful findings based on the available data.

## ✨ Analysis Features

### 🔍 Data Understanding and Quality Assessment

- Dataset overview and structure inspection.
- Identification of data types.
- Checking missing values.
- Detection of duplicate records.
- Identification of potential outliers.

### 🧹 Data Cleaning and Preparation

- Removal of duplicate records.
- Identification and removal of unusual values in StudyHours.
- Verification of missing values.
- Data type optimization.
- Preparation of the cleaned dataset for further analysis.

### 📈 Exploratory Data Analysis

- Univariate analysis of individual variables.
- Descriptive statistical summaries.
- Distribution analysis using histograms.
- Outlier inspection using boxplots.
- Frequency analysis of categorical variables.
- Group-based comparisons using GroupBy.
- Aggregation plots for comparing student groups.

### 🔗 Multivariate Analysis

- Pairwise analysis of selected variables.
- Examination of relationships with ExamScore.
- Pair Plot visualization.
- Correlation matrix.
- Correlation heatmap.

### 🧪 Statistical Hypothesis Testing

The project includes four statistical tests:

- Welch's Independent Samples T-Test.
- Mann–Whitney U Test.
- Chi-Square Test of Independence.
- One-Way ANOVA.

A significance level of 0.05 was used to evaluate the statistical results.

## 🧹 Data Cleaning and Preparation

The initial dataset contained 14,003 records and 16 features.

During the data quality assessment:

- 1,534 duplicate records were identified and removed.
- 22 unusual values in the StudyHours column were identified and removed after duplicate removal.
- No missing values were found.

### Final Dataset

| Property | Result |
|---|---:|
| Initial Records | 14,003 |
| Removed Duplicate Records | 1,534 |
| Removed StudyHours Outliers | 22 |
| Final Records | 12,447 |
| Features | 16 |
| Missing Values | 0 |
| Remaining Duplicate Records | 0 |

The final cleaned dataset contained **12,447 records and 16 features**.

## 📊 Exploratory Data Analysis

The analysis explored individual variables and comparisons between different student groups.

The main areas included:

- Study hours and exam performance.
- Attendance and exam performance.
- Motivation levels and exam scores.
- Educational resource levels and exam scores.
- Gender-based performance comparisons.
- Learning style categories.
- Internet access and extracurricular participation.
- Relationships among selected numerical variables.

Visualizations were used to make distributions, comparisons, and patterns easier to understand.

## 🧪 Statistical Analysis

Four hypothesis tests were conducted to investigate selected differences and associations.

| Test | Comparison | P-value | Result |
|---|---|---:|---|
| Welch T-Test | Female vs. Male Exam Scores | 0.0675 | Not Significant |
| Mann–Whitney U | Female vs. Male Exam Score Distributions | 0.0665 | Not Significant |
| Chi-Square | Gender and Extracurricular Participation | 0.9471 | Not Significant |
| One-Way ANOVA | Exam Scores Across Learning Style Categories | 0.1762 | Not Significant |

All p-values were greater than 0.05. Therefore, the tests did not provide sufficient statistical evidence to reject their respective null hypotheses.

## 💡 Key Findings

The analysis revealed several important observations:

- Female and male students had relatively similar average exam scores.
- Students with low, medium, and high motivation levels showed relatively close average exam scores.
- Differences in average exam scores across educational resource levels were small.
- More study hours did not consistently correspond to higher exam scores.
- Most selected variables showed very weak linear relationships with ExamScore.
- No statistically significant differences or associations were established in the four hypothesis tests.
- A strong negative correlation was observed between ExamScore and FinalGrade, which may be related to how final grades are assigned.

These findings describe the patterns observed in the available dataset and should not be interpreted as evidence of cause-and-effect relationships.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Data Format:** CSV
- **Project Documentation:** Markdown

## 📦 Installation

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Git

### Setup Steps

**1. Clone the repository:**

```bash
git clone https://github.com/yourusername/student-performance-analysis.git
```

**2. Navigate to the project directory:**

```bash
cd student-performance-analysis
```

**3. Install the required libraries:**

```bash
pip install -r requirements.txt
```

**4. Start Jupyter Notebook:**

```bash
jupyter notebook
```

**5. Open the analysis notebook:**

```text
student_performance.ipynb
```

## 🚀 Usage

After opening the notebook:

1. Run the notebook cells in order.
2. Review the initial dataset structure and data quality.
3. Follow the data cleaning and preparation steps.
4. Explore descriptive statistics and visualizations.
5. Review group comparisons and multivariate analysis.
6. Examine the statistical hypothesis testing results.
7. Read the final EDA findings and conclusions.

The notebook contains the complete analysis workflow, including Python code, visualizations, and explanations of the results.

## 📁 Project Structure

```text
student-performance-analysis/
│
├── README.md
│
├── requirements.txt
│
├── student_performance.csv
│
└── student_performance.ipynb
```

## 📝 Conclusion

This project provides an exploratory overview of student performance and learning behavior using 12,447 cleaned records.

Through data cleaning, descriptive statistics, visualizations, group comparisons, correlation analysis, and statistical hypothesis testing, the project examines several factors related to academic performance.

The findings show that most examined student groups had relatively similar average exam scores, while most selected relationships with exam performance were very weak.

The project demonstrates a complete exploratory data analysis workflow and provides a foundation for further investigation into student performance and learning behavior.

---

## 👩‍💻 Author

**Nazanin Montazeri**

Data Analysis Project | Python | Exploratory Data Analysis (EDA)

