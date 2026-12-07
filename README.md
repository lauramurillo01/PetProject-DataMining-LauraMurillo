# Sibling Conflict: More Time Together, More Fights?

## Project Overview

This project was developed as part of the Massive Data Mining course at Universitat Pompeu Fabra (UPF).

The aim of this project is to investigate the relationship between the amount of time two siblings spend together and the frequency of their arguments. Additionally, the analysis explores whether factors such as mood, time of day and daily routines influence the occurrence of conflicts.

The data was collected manually over a period of 63 days through daily observations and individual argument records. Both participants have been anonymised to preserve their privacy.

#### Research Questions

- Does spending more time together lead to more arguments?
- Does the probability of having an argument increase with the number of hours spent together?
- Is there a relationship between mood and argument frequency?
- Are arguments more frequent at particular times of the day?
- How does conflict frequency evolve over time?

## Repository Structure

```text
├── data/
│   ├── arguments.csv
│   ├── daily_tracking.csv
│   └── Pet_project_data.xlsx
│
├── figures/
│   ├── argument_probability.png
│   ├── arguments_by_time_of_...
│   ├── evolution_of_arguments...
│   ├── hours_vs_arguments.png
│   └── mood_vs_arguments.png
│
├── notebook/
│   └── analysis.ipynb
│
├── report/
│   └── Sibling_Conflict_Report...
│
├── README.md
│
└── requirements.txt
```

## Dataset

The project uses two complementary datasets:

### Daily Tracking

`data/daily_tracking.csv`

Contains daily observations, including:

- Date
- Hours spent together
- Number of arguments
- Mood of both participants
- Additional daily information

### Argument Records

`data/arguments.csv`

Contains information about individual arguments, including:

- Date
- Time of the argument
- Duration
- Intensity

The original collected data is stored in
`data/Pet_project_data.xlsx`.

## Methodology

The analysis was conducted using Python in a Jupyter Notebook and includes:

1. Data loading and preprocessing.
2. Exploratory data analysis.
3. Descriptive statistics.
4. Correlation analysis.
5. Argument probability analysis.
6. Mood and conflict analysis.
7. Temporal pattern analysis.
8. Data visualisation and interpretation.

## Main Results

| Metric                           |      Value |
| -------------------------------- | ---------: |
| Observation period               |    63 days |
| Total arguments                  |         42 |
| Total hours spent together       |      346.5 |
| Total time spent arguing         | 59 minutes |
| Days with arguments              |     52.38% |
| Percentage of time spent arguing |      0.28% |

The analysis suggests a weak positive relationship between the amount of time spent together and the number of arguments.

Although spending more time together increases the probability of experiencing an argument, the number of arguments per hour generally decreases as the amount of time spent together increases.

These results suggest that spending more time together does not necessarily imply a higher intensity of conflict.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook

## How to Run the Project

1. Download or clone this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib scipy jupyter
   ```
3. Open `notebook/analysis.ipynb`.
4. Run all notebook cells to reproduce the analysis.

## Final Report

The complete project report is available in the `report/` directory and includes the research objectives, methodology, results, discussion and conclusions.

## Limitations

- The dataset is based on only two participants.
- Observations were collected manually and may contain subjective assessments.
- The observation period is relatively limited.
- External factors may influence the occurrence of arguments.
- Correlation does not imply causation.

Consequently, the results should be interpreted as an exploratory analysis rather than generalisable conclusions about sibling relationships.

## Academic Context

- University: Universitat Pompeu Fabra (UPF)
- Degree: Mathematical Engineering in Data Science
- Course: Massive Data Mining
- Academic year: 2026–2027
- Project: Pet Project

## Author

Laura Murillo Guijarro [@lauramurillo01] (https://github.com/lauramurillo01)
