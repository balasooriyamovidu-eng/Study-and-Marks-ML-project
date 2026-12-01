# Study Time and Marks Analysis

A small data science project that studies how study time relates to student marks. It uses a synthetic dataset of 1000 student records, analyzes it with pandas, and visualizes the results with Seaborn and Matplotlib.

This project is meant for education and testing.

## Project Goals

- Generate a realistic dataset of student study time and marks
- Clean and explore the data with pandas
- Measure the correlation between study time and marks
- Visualize patterns and relationships with Seaborn and Matplotlib

## Dataset

The dataset has 1000 rows and the following columns:

| Column         | Description                                  |
|----------------|----------------------------------------------|
| `student_id`   | Unique ID for each student                   |
| `study_hours`  | Average study hours per week                 |
| `marks`        | Exam marks out of 100                        |

The data is generated synthetically, so it is safe to share and use for practice.

## Technologies Used

- Python 3
- pandas
- NumPy
- Seaborn
- Matplotlib

## Installation

```bash
pip install pandas numpy seaborn matplotlib
```

## Project Structure

```
study-time-and-marks/
├── README.md
├── generate_data.py      # Creates the 1000-row dataset
├── analysis.py           # Analysis with pandas
├── visualize.py          # Plots with Seaborn and Matplotlib
└── data/
    └── students.csv      # Generated dataset
```

## How to Run

1. Generate the dataset:
   ```bash
   python generate_data.py
   ```
2. Run the analysis:
   ```bash
   python analysis.py
   ```
3. Create the plots:
   ```bash
   python visualize.py
   ```

## Analysis

The analysis includes:

- Summary statistics for study hours and marks
- Correlation between study hours and marks
- Average marks grouped by study-hour ranges

## Visualizations

- Scatter plot of study hours vs. marks with a regression line (Seaborn)
- Histogram of marks distribution (Matplotlib)
- Correlation heatmap (Seaborn)

## Sample Results

After running the analysis, you should see a positive correlation between study hours and marks. Exact values will vary slightly because the data is randomly generated, unless a random seed is set.

## Purpose

- Education: learn pandas, data cleaning, and basic statistics
- Testing: practice data visualization and correlation analysis

## License

This project is free to use for learning and testing.
