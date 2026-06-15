# IPL Cricket Data Analysis (2007–2024)

An exploratory data analysis of the Indian Premier League across 17 seasons and 1,095+ matches. The project uses Python to study team performance, batting and bowling records, toss strategy, venue patterns, and season-wise trends.

A detailed analysis report is available separately in the repository. This README provides a high-level overview of the project, its findings, and how to run it.

---

## Objectives

The analysis answers five core questions:

1. Which teams have been the most successful franchises in IPL history?
2. Does winning the toss translate into winning the match?
3. Who are the top run-scorers and wicket-takers across all seasons?
4. Which venues have hosted the most matches?
5. How has match volume changed season by season?

---

## Dataset

Two CSV files form the foundation of the analysis:

| File              | Contents                                          |
|-------------------|---------------------------------------------------|
| `matches.csv`     | Match-level data: teams, toss, winner, venue, MOM |
| `deliveries.csv`  | Ball-by-ball data: batter, bowler, runs, wickets  |

Coverage: **17 seasons (2007 to 2024), 1,095+ matches, 260,000+ deliveries.**

---

## Project Structure

```
IPL_Cricket_Analysis/
├── IPL_Cricket_Analysis.ipynb    Main analysis notebook
├── matches.csv                   Match-level data
├── deliveries.csv                Ball-by-ball data
├── Report.pdf                    Detailed analysis report
├── README.md                     Project overview
└── charts/                       Generated visualisations
```

---

## Key Findings

### Team Performance
Mumbai Indians lead the league with 144 wins, followed by Chennai Super Kings (138) and Kolkata Knight Riders (131).

### Toss Impact
The toss winner goes on to win the match around 51% of the time, only marginally above a coin flip. The toss is not a strong predictor of match outcome.

### Top Batsmen (All-Time Runs)
1. V Kohli (6,529)
2. S Dhawan (6,186)
3. DA Warner (5,878)

### Top Bowlers (All-Time Wickets)
1. DJ Bravo (183)
2. SL Malinga (170)
3. A Mishra (166)

### Season Trends
Match volume peaked during the 2012 and 2013 seasons (74+ matches each). Dips appear in 2009 (held in South Africa) and 2020 (UAE, COVID-19).

For deeper interpretation of these results, refer to the full report in the repository.

---

## Analyses Covered

- Total matches, seasons, and teams overview
- Top 10 teams by wins
- Toss winner vs match winner correlation
- Toss decision distribution (bat vs field)
- Top 10 batsmen by total runs
- Top 10 bowlers by wickets (excluding run-outs and retirements)
- Top 10 venues by matches hosted
- Season-wise match volume trend
- Player of the Match leader

---

## Tools and Libraries

| Tool         | Purpose                              |
|--------------|--------------------------------------|
| Python 3.9+  | Core language                        |
| Pandas       | Data loading, cleaning, aggregation  |
| Matplotlib   | Bar, line, and pie charts            |
| Seaborn      | Styled visualisations                |
| Jupyter      | Interactive notebook environment     |

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/ipl-cricket-analysis.git
cd ipl-cricket-analysis
```

### 2. Install dependencies
```bash
pip install pandas matplotlib seaborn jupyter
```

### 3. Add the data files
Place `matches.csv` and `deliveries.csv` in the project root.

### 4. Launch the notebook
```bash
jupyter notebook IPL_Cricket_Analysis.ipynb
```

Run all cells to reproduce the charts and statistics.

---

## About

This project was built as part of a data analyst portfolio to demonstrate practical skills in real-world data wrangling, multi-dimensional aggregation, visualisation, and translating numerical output into clear insight.

**Dataset source:** publicly available IPL match and delivery data from Kaggle and CricSheet.

**Contact:** [Add your name, email, and LinkedIn here]
