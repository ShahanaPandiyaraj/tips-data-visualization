
# Tips Data Visualization

Exploratory visual analysis of the Seaborn `tips` dataset (244 restaurant meals) using Matplotlib and Seaborn.

## Questions
1. How are bills distributed?
2. Do tipping habits differ by day?
3. Does a bigger bill mean a bigger tip?
4. Which variables move together?

## Charts
| Question | Chart |
|---|---|
| Bill distribution | Histogram |
| Tips by day | Box plot (tip as % of bill) |
| Bill vs tip | Scatter plot with regression line |
| Relationships | Annotated correlation heatmap |
| Party size | Bar chart (zero baseline) |

![Dashboard](tips_dashboard.png)

## Key findings
- Median bill is about $18; the middle half falls between $13 and $24.
- Median tip is 15-16% on every day. Weekend tips look bigger only because bills are bigger.
- Bill and tip correlate at 0.68, yet tip percentage falls as the bill grows (-0.34).
- Larger parties tip a lower share, but sizes 1, 5 and 6 have very few meals.

## Design choices
- Colour-blind-safe palette; blue = lunch, orange = dinner.
- Titles state the finding; every axis has labels and units.
- Limitations: one restaurant, 244 rows, correlation is not causation.

## Run it
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook tips_visualization.ipynb

## Files
- `tips_visualization.ipynb` — full analysis
- `tips_dashboard.png` — 2x2 dashboard
- `tips_bar_party_size.png` — bar chart
