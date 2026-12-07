# The Impact of Test Preparation Courses on Student Academic Performance

## About Me
I am a freshman learning how Python can be used to explore a simple dataset.

## My Question
Do students who participated in test preparation courses score significantly higher on exams than those who did not?

## My Dataset
This small **practice dataset** is a public Kaggle dataset (Students Performance in Exams). It contains students' gender, parental level of education, lunch type, whether they completed a test preparation course, and their math, reading, and writing scores. It is provided for learning Python; it is not intended as a research-quality education dataset.

## Python Tools
- Python
- pandas
- matplotlib

## Results
### Figure 1. Test preparation course and math score
![Scatter plot](images/test_prep_vs_math_score.png)

In this practice dataset, students who completed the test preparation course have a slightly higher average math score, but the score distributions still overlap, so participation alone does not explain all differences.

### Figure 2. Average scores by group
![Bar chart](images/average_scores_by_group.png)

Students who did and did not complete the test preparation course show differences in average math, reading, and writing scores, but the differences are limited.

## Code I Can Explain
### 1. Read a CSV file
```python
df = pd.read_csv('StudentsPerformance.csv')
