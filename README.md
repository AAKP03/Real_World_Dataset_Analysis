# Real World Dataset Analysis Using Python

Module 2 of my learning journey with Codomax Digital Solutions. This project analyses a real world dataset, the Palmer Penguins dataset, using Python, Pandas, NumPy and Matplotlib.

## Objectives
1. Import, clean and explore a real world dataset with Pandas.
2. Handle missing values and duplicates.
3. Filter, sort, group and aggregate the data.
4. Analyse relationships between variables and build visualisations.
5. Write a data analysis summary.

## Dataset
The Palmer Penguins dataset has measurements of 344 penguins from three species (Adelie, Chinstrap and Gentoo) collected by researchers in Antarctica. It includes bill length, bill depth, flipper length, body mass, island and sex.

## Files
1. Real_World_Dataset_Analysis.ipynb : the full analysis notebook
2. penguins_size.csv : the original dataset
3. penguins_cleaned.csv : the cleaned data with new columns
4. analysis_charts.png : six charts from the analysis
5. correlation_heatmap.png : the correlation heatmap

## Data cleaning
1. Removed 2 rows that had no measurements at all.
2. Labelled 9 missing sex values as Unknown instead of guessing them.
3. Fixed one hidden bad entry (a full stop) in the sex column.
4. Checked for duplicates and found none.
5. Created new columns: body mass in kg, bill ratio and size class.

## Key findings
1. Gentoo penguins were the heaviest species, with an average body mass of about 5076.0 g.
2. Males were heavier than females on average 4545.7 g.
3. Flipper length and body mass have a strong positive correlation of about 0.87.
4. Species and island overlap, so island effects are hard to separate from species effects.

## How to run
1. Open the notebook in Google Colab.
2. Upload penguins_size.csv to the Colab Files panel.
3. Click Runtime, then Run all.

## Tools
Python, Google Colab, Pandas, NumPy, Matplotlib

## Author
Araliya Paranawithana
