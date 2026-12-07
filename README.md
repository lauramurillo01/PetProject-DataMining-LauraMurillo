This is my PetProject.


# Sibling conflict: more time together, more fights?

Personal project for *Mining Massive Datasets* (UPF), Laura Murillo Guijarro (u252070).

I tracked, for 63 consecutive days (5 Oct - 6 Dec 2026), how many hours I spent with my brother,
both our moods, and every argument between us (time, duration, intensity), to test whether
more time together goes with more arguments.

## Contents
| File | What it is |
|---|---|
| `data.xlsx` | The dataset. Tab `Daily_tracking` (one row per day) and `Arguments_trackig ` (one row per argument). Free-text notes were removed; the people are coded P1 (me) and P2 (my brother). Rows marked `x` are days not observed. |
| `analysis.py` | Cleans the data, prints every number used in the report and writes the figures. |
| `figures/` | Figures used in the report (output of `analysis.py`). |

## Data dictionary
**Daily_tracking**: `Date`, `Day_of_the_week`, `Hours_together` (estimate, 0.5 h steps), `Mood_P1`, `Mood_P2` (1-5),
`Num_Arguments`, `Events` (1 = exam/test/birthday/injury etc.).
**Arguments_trackig**: `Id_Argument`, `Date`, `Time_Argument`, `Duration_Argument_Min`, `Intensity_Level` (1-5).
Definition of an argument: shouting, slammed door, physical fight or insults; playful bickering excluded;
a pause longer than 5 minutes followed by a restart counts as a new argument.

## Reproduce
```bash
pip install pandas numpy scipy statsmodels matplotlib openpyxl
python analysis.py PET_PROJECT_DM_anonymised.xlsx
```

## Method summary
Spearman correlation with permutation test, bootstrap CIs, equi-depth bins, association-rule metrics
(support, confidence, lift) with Fisher's exact test, Poisson regression, time-of-day windows.