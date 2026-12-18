# CS5805 - Information Visualization
## Class Project - Group N

This project tests ten hypotheses about student quiz marks using visualizations.
The data contains the attempts of three quizzes taken between March 2022 and March 2025.

## 1. Setup

Requirement: Python 3.12 (the version used for this project)

1. Open a terminal in the project folder.

2. Create and activate a virtual environment.

   Windows:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```

   Mac / Linux:
   ```
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the libraries.
   ```
   pip install -r requirements.txt
   ```

4. Check that the CSV files are in the `dataset` folder, as shown in section 2.

5. Open the notebook.
   ```
   jupyter notebook code.ipynb
   ```

6. Run all the cells from top to bottom (Restart and Run All). Later cells use
   variables created in earlier cells, so the order is important.

## 2. Structure

### Project folder

```
ClassProject-GroupN/
|-- code.ipynb              Source code and charts
|-- requirements.txt        Python libraries needed
|-- README.md               This file
|-- dataset/
    |-- marks/
        |-- quiz1/quiz1_marks.csv
        |-- quiz2/quiz2_marks.csv
        |-- quiz3/quiz3_marks.csv
```

### Sections of code.ipynb

| Section | Content |
|---|---|
| 1. Importing Libraries | pandas, matplotlib and seaborn |
| 2. Load dataset | Loads the three CSV files and combines them |
| 3. Data Overview | Size, columns and basic statistics |
| 4. Data Cleaning | Prepares the data for the charts |
| 5.1. Task 1 | The five given hypotheses |
| 5.2. Task 2 | Our own five hypotheses |

## 3. Walkthrough of the code

### Loading the data (sections 2 and 3)

The code finds the quiz folders, reads each CSV file and adds a `Quiz` column. The three
quizzes are then combined into one table called `df`, with 32,596 attempts. Missing
values are written as `-` in the files, so they are read as empty values.

### Data cleaning (section 4)

| Step | What is done | Reason |
|---|---|---|
| 4.1 | Keep only finished attempts (32,407 rows) | Unfinished attempts have no marks |
| 4.2 | Fill blank answers with 0 | Blank answers earned no marks in the total grade |
| 4.3 | Convert the date columns | Needed to sort attempts and get the day and year |
| 4.4 | Convert time taken to minutes | It is stored as text, such as "7 mins 25 secs" |
| 4.5 | Find time outliers and save capped times in a new column | Some quizzes were left open for days |
| 4.6 | Number the attempts of each student | Needed to compare first attempts and retries |

The charts use the original times, not the capped ones. Very long times are handled with
time groups, medians or a log scale.

### Task 1 - Given hypotheses (section 5.1)

| No. | Hypothesis | Chart |
|---|---|---|
| 5.1.1 | Students who take longer tend to score higher | Line chart |
| 5.1.2 | Some questions are consistently harder than others | Heatmap |
| 5.1.3 | High performers improve consistently, while low performers show erratic progress | Stacked bar chart |
| 5.1.4 | Difficult questions take longer, but high performers answer them faster | Dumbbell chart |
| 5.1.5 | There is an optimal time range for higher scores | Diverging bar chart |

### Task 2 - Own hypotheses (section 5.2)

| No. | Hypothesis | Chart |
|---|---|---|
| 5.2.1 | Students who get low marks are more likely to try again | Lollipop chart |
| 5.2.2 | Students finish faster when they retry a quiz | Box plot |
| 5.2.3 | Students retry Quiz 1 more than the other quizzes | Grouped bar chart |
| 5.2.4 | Students score higher at the weekend than on weekdays | Dot plot |
| 5.2.5 | Newer year groups score higher than older ones | Line chart |

A NOTE below each chart lists the assumptions used.

### Main variables

| Variable | Meaning |
|---|---|
| `df` | All finished attempts after cleaning |
| `first` | Only the first attempt of each student in each quiz |
| `high_students` | Students whose average first-attempt grade is at or above the median |