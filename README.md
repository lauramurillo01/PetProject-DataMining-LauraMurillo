# Sibling Conflict: More Time Together, More Fights?

Personal project for *Mining Massive Datasets* (Data Mining), Universitat Pompeu Fabra, 2026.
Author: Laura Murillo Guijarro (u252070).

**Question.** Does spending more time with my brother coincide with more arguments? Do low moods go with more arguments? Is there an hours-together level or a time of day at which arguments become more likely?

**Data.** I recorded, by hand, 63 consecutive days (5 Oct - 6 Dec 2026): hours together, my mood and my brother's mood (1-5), and every argument (time, duration, intensity). Arguments = shouting, slammed door, physical fight or insults; playful bickering with laughter excluded; a discussion that pauses >5 min and restarts is a new argument.

## Main findings
| Finding | Result |
|---|---|
| Arguments | 42 in 63 days (0.67/day); 33 days with at least one; 59 minutes in total (0.3 % of time together) |
| Hours together vs. arguments | Spearman rho = 0.22 (95 % CI -0.02 to 0.43, permutation p = 0.09); Poisson rate ratio 1.07 per extra hour (0.97-1.17) |
| Shape | Rises then flattens: 0.33 / 0.63 / 0.86 / 0.78 arguments per day for 0-2.5 / 3-4.5 / 5-7 / 7.5+ h; arguments *per hour together* fall from 0.18 to 0.08 |
| Mood | No relation at all |rho| < 0.2, CIs include 0); cross-validated AUC 0.53 (moods) vs 0.62 (hours) |
| Time of day | Two peaks, k-means centres at ~14:00 and ~21:00 |

None of the associations is statistically significant at 5 %; see the report's *Limitations*.

## Repository layout
```
data/
  daily_tracking.csv   one row per day (date, weekday, hours_together, mood_P1, mood_P2, notable_event, event_type)
  arguments.csv        one row per argument (id, date, time, duration_min, intensity)
notebooks/
  prepare_data.py      spreadsheet -> clean, anonymised CSVs (raw .xlsx is NOT included)
  analysis.py          all statistics, tables and figures
figures/               fig1_hours_vs_arguments.png, fig2_time_and_timeline.png
results/               results.json (every number quoted in the report), table1_predictors.csv,
                       by_hours_bin.csv, threshold_scan.csv, daily_with_features.csv
report/                final 3-page report (.docx)
README.md
```

## Methods (short)
Spearman correlation with permutation tests and bootstrap CIs; Poisson and logistic regression for daily counts (variance/mean = 0.82, so no overdispersion); binning of hours; support/confidence/lift of simple rules; k-means on the time of day; Mahalanobis distance and isolation forest for unusual days; repeated 5-fold cross-validation (logistic regression, ROC-AUC). A scan over 10 hours-together cut points is exploratory (Bonferroni alpha = 0.005).

## Data-cleaning notes
* Since the data was manually recorded by me there was nothing to clean about the dataset. 

## Limitations
63 days, one pair of siblings, self-recorded from memory; hours together and "argument" are my own judgement; observation may change behaviour; exams are a confounder. See the report.

## Generative AI statement
Data were collected by hand. I used ChatGPT to help me know in which direction to take my project. It helped me decide how I was going to analyze data, what tables, statistics and other results I needed to get with my pyhton code. It also helped me correct any mistakes (spelling, grammar) on my report. 

## Author
Laura Murillo Guijarro [@lauramurillo01] (https://github.com/lauramurillo01)