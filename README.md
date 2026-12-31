# IPL Data Analysis

Exploratory data analysis and visualizations of IPL match, batting, and bowling statistics in [data...ipl.ipynb](data...ipl.ipynb).

## Repository Contents

| File | Description |
| :--- | :--- |
| `data...ipl.ipynb` | Jupyter notebook containing data cleaning, statistical summaries, and visualizations |
| `matches.csv` | Match-level dataset (74 matches, 22 columns) |
| `orange_cap.csv` | Top run-scorers dataset |
| `purple_cap.csv` | Top wicket-takers dataset |
| `deliveries.csv` | Ball-by-ball deliveries dataset |
| `images/` | Exported graph PNGs from the notebook |

## Tech Stack

- **Python** (`numpy`, `pandas`)
- **Visualization** (`matplotlib`, `seaborn`)

## Data Cleaning

In `data...ipl.ipynb`, `matches.csv` is cleaned before analysis by:
- Converting `highscore`, `first_ings_score`, `wb_runs`, and `wb_wickets` to numeric types.
- Imputing missing numeric fields (`highscore`, `first_ings_score`, `second_ings_score`, `balls_left`) with their column means.
- Filling missing categorical/text fields (`match_winner`, `toss_winner`, `player_of_the_match`, `top_scorer`, `best_bowling`, `best_bowling_figure`, `first_ings_wkts`, `second_ings_wkts`) with default placeholders.

## Summary of Graphs & Key Findings

### 1. Match Wins by Team *(Dual Count & Bar Plot)*
- **Chart:** Side-by-side `seaborn.countplot` and `seaborn.barplot` of `match_winner` across 74 matches.
- **Findings:**
  - **PBKS:** 11 wins
  - **RCB:** 10 wins
  - **GT:** 9 wins
  - **DC & MI:** 8 wins each
  - **SRH & LSG:** 6 wins each
  - **KKR:** 5 wins
  - **CSK & RR:** 4 wins each
  - **Not decided:** 3 matches

![Match Wins by Team](images/match_wins_by_team.png)

### 2. How Teams Win *(Bar Chart)*
- **Chart:** `matplotlib` bar chart comparing wins by runs (`wb_runs`) vs. wins by wickets (`wb_wickets`).
- **Findings:**
  - **Won by wickets (chasing):** 37 matches
  - **Won by runs (defending):** 33 matches

![How Teams Win](images/winning_method.png)

### 3. Top 3 Players by Cumulative High Score *(Horizontal Bar Chart)*
- **Chart:** `barh` plot summing `highscore` grouped by `top_scorer`.
- **Findings:**
  1. **Nicholas Pooran:** 293.0
  2. **Virat Kohli:** 269.0
  3. **Sai Sudarshan:** 253.0

![Top 3 Players by Cumulative High Score](images/top3_cumulative_highscore.png)

### 4. Additional Match & Season Highlights
- **Most Played Venue:** **Narendra Modi Stadium, Ahmedabad** (9 matches)
- **Toss Impact:** Toss winners won the match **56.76%** of the time (across 74 matches)
- **Top 10 Player of the Match Awards:** Led by **Krunal Pandya** (3) and **Shreyas Iyer** (3), followed by Ishan Kishan, Noor Ahmad, Rajat Patidar, Prasidh Krishna, Mitchell Starc, Prabhsimran Singh, Mohammed Siraj, and KL Rahul (2 each)
- **Most Frequent Match Top Scorers (Top 3):** **Virat Kohli** (4), **Nicholas Pooran** (4), **Ishan Kishan** (3)
- **Best Bowling Figure:** **Mitchell Starc** (`5--35`)
- **Purple Cap (`purple_cap.csv`):** **Prasidh Krishna** — **25** wickets (best figure: `4--41`)
- **Orange Cap (`orange_cap.csv`):** **Sai Sudharsan** (GT) — **759** runs (average: **54.21**)

## How to Run

1. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```
2. Open and run `data...ipl.ipynb` in Jupyter Notebook or VS Code.
