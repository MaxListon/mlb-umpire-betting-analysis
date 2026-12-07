# MLB Umpires and Their Influence on Sports Betting Lines

INFO 201 group project at the University of Washington. We asked whether the home-plate umpire assigned to an MLB game is associated with the betting lines for that game.

**Team:** Nick Harper, Aidan Ma, Alexander Alabyev, Max Liston
**Tools:** R (dplyr, ggplot2)
**Data:** 2021 MLB regular season, 2,311 games after the merge

## The question

Umpires are supposed to be neutral, so sportsbooks shouldn't need to account for who is calling a game. We tested that across a full season with four questions:

| Question | What we found |
|---|---|
| Do certain home-plate umpires line up with higher or lower **opening totals** (over/under)? | No. Average opening totals were very similar across umpires. |
| Do umpires with high-scoring games see bigger **movement** from opening to closing total? | No clear relationship. |
| Does the umpire affect the home team's **opening moneyline**? | No. The home team was favored on average (about -75), which reflects home-field advantage rather than the umpire. |
| Do **closing totals** still differ by umpire? | No. Most umpires' closing totals sit in the same 8 to 9 run range. |

![Box plot of closing totals for each home-plate umpire. Nearly every umpire's middle range sits between 8 and 9 runs.](images/closing-totals-by-umpire.png)

*Closing totals for each home-plate umpire (one box per umpire, names removed). The boxes overlap almost completely.*

## Data and method

- **Betting lines:** Sportsbook Reviews CSVs with opening and closing moneylines, run lines and over/under totals for every 2021 game.
- **Game context:** [Retrosheet](https://www.retrosheet.org/gamelogs/index.html) game logs with teams, scores, starting pitchers, attendance and the umpiring crew.
- **Joining them:** the two sources used different date formats and team abbreviations, so we standardized dates to YYYY-MM-DD, matched team codes, reshaped the betting data from one row per team to one row per game, and joined on date, home team and away team. About ten doubleheader games were dropped to keep the join one-to-one.
- **Analysis:** per-umpire averages and distributions of opening totals, total movement, home moneylines and closing totals, compared visually.

## Limitations

This is an exploratory, visual analysis of one season, not a causal model. It doesn't control for weather, starting pitchers, injuries or team strength, and "no visible difference" is not proof that umpires have no effect.

## Files

- [Final presentation (PowerPoint)](_Info%20final%20Pres.pptx): questions, charts, findings and limitations.
- [Code and write-up (PDF)](info%20final%20pres%20code.pdf): the R code for the data join and analysis, with output.

The raw CSVs and the original R source file aren't in this repo, so the analysis can't be re-run from here. The PDF shows the full code and its output.
