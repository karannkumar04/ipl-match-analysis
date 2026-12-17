# IPL Match Analysis (Python, Pandas)

A Jupyter notebook that analyses 950 Indian Premier League matches from 2008 to 2022. It cleans the data, then answers six questions about the toss, chasing, teams, finals, players and venues.

![Share of matches won by each team](images/win_rate.png)

![Toss winners who chose to field first, by season](images/field_first.png)

## What it shows

- **The toss hardly matters:** the toss winner won 51.7% of matches, which could be luck.
- **Chasing helps a little:** the chasing team won 54.6% of matches. Since 2016, most toss winners have chosen to field first in every season.
- **Best win rate:** Chennai Super Kings with 58%, just ahead of Mumbai Indians with 57%, among teams with at least 50 matches.
- **Most titles:** Mumbai Indians with 5, then Chennai Super Kings with 4.
- **Most Player of the Match awards:** AB de Villiers with 25.
- **Venues:** chasing teams won 68% of matches at Sawai Mansingh Stadium in Jaipur, but 40% at MA Chidambaram Stadium in Chennai. These are only 47 and 65 matches, so some of the gap may be luck.

## Cleaning

- Teams that only changed their name are counted as one, such as Delhi Daredevils and Delhi Capitals.
- Stadiums that were renamed or spelled differently are counted as one, which takes 49 venue names down to 33.
- The 51 missing cities were filled in from the stadium name.
- The 4 matches with no winner are left out when comparing winners. The 14 super over matches are left out when comparing batting first with chasing.

## Run it

You need [Python 3.11+](https://www.python.org/downloads/). On Windows:

```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m notebook IPL_Match_Analysis.ipynb
```

Then choose **Run > Run All Cells**. You can also read the notebook here on GitHub without installing anything.

## Files

| Path | What it is |
|---|---|
| `IPL_Match_Analysis.ipynb` | All the code, tables and charts |
| `data/ipl-matches.csv` | Match data, unchanged |
| `images/` | Charts saved by the notebook |

## Data source

[IPL 2008 to 2022 All Match Dataset](https://www.kaggle.com/datasets/vora1011/ipl-2008-to-2021-all-match-dataset) on Kaggle by Sahil Vora, who credits [Cricsheet](https://cricsheet.org/). The data is shared under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/).
