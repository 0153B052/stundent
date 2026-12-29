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
In this practice dataset, students who completed the test preparation course have a slightly higher average math score, but the score distributions still overlap, so participation alone does not explain all differences. Students who did not complete the course also show differences in average math, reading, and writing scores, but the differences are limited.

![Figure 1](https://raw.githubusercontent.com/0153B052/animal/main/image/test_prep_vs_math_score.png)

![Figure 2](https://raw.githubusercontent.com/0153B052/animal/main/image/average_scores_by_group.png)

## Code I Can Explain

1. Read a CSV file

```python
df = pd.read_csv('StudentsPerformance.csv')
```

This reads the CSV file and stores the table in a pandas DataFrame called `df`.

2. Calculate average scores

```python
df.groupby('test preparation course')[['math score', 'reading score', 'writing score']].mean()
```

This groups students by whether they completed the test preparation course and calculates the average scores for each group.

3. Plot a bar chart

```python
df.groupby('test preparation course')['math score'].mean().plot(kind='bar')
```

This draws a bar chart comparing the average math score of students who completed the course with those who did not.

## Notebook

[Open the Jupyter notebook](notebook/Untitled5.ipynb)

## How I Used GenAI

I asked GenAI to explain how to group data by test preparation course and plot the average scores. I then checked the code and made sure I could explain what it did.

## What I Learned

I learned how to read a CSV file, calculate group averages, create figures, organize a GitHub repository, and explain Python code in my own words.

## Project Demonstration Video

[Watch the demo video](video/Video%20Project%201.mp4)
