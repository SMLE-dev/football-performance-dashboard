<img width="236" height="288" alt="squad_usage" src="https://github.com/user-attachments/assets/30d5c3e3-05a2-43ca-bc4d-b52d181bd7aa" />
<img width="480" height="104" alt="position_summary" src="https://github.com/user-attachments/assets/9fd5009c-e4cf-41b1-9701-5ac55a1fa6d9" />
<img width="887" height="296" alt="footballanalysisdashboard3" src="https://github.com/user-attachments/assets/d8a20def-f319-407a-ae32-0419e38f6d9d" />
<img width="945" height="500" alt="footballanalysisdashboard2" src="https://github.com/user-attachments/assets/eaa5846a-0655-4c31-9a4d-3e94d87f4586" />
<img width="907" height="433" alt="footballanalysisdashboard1" src="https://github.com/user-attachments/assets/666642aa-c826-456a-8a5b-8a23876ac1d7" />
<img width="575" height="256" alt="U23_recruitment" src="https://github.com/user-attachments/assets/5d6aff95-e6fe-4dcb-ab37-56b972646c23" />
<img width="569" height="344" alt="U23" src="https://github.com/user-attachments/assets/c9f2c6e9-4204-42c7-8960-32ac6ddb8da8" />

Football Performance Dashboard (Excel)

A dashboard for comparing teams, shortlisting players and reviewing squad usage, built step by step in Excel from a 120-player season dataset.

Data
Source: one row per player, 120 players across 12 teams (T01 to T12), 10 players per team (4 forwards, 5 midfielders, 1 defender).
Original columns: PlayerID, Player, TeamID, Position, Age, Appearances, Goals, Assists, MinutesPlayed.
Key: always use PlayerID. Some names repeat (for example, two players named Collins Mutua).
Data caveats (read before using any ranking)
Assists exceed goals (350 vs 269), which is impossible for real assists. Treat G+A as an "Output Index", not verified goal involvements.
Goals, assists and minutes are almost uncorrelated (r of roughly 0.06 to 0.08), which suggests synthetic data. Use rankings as indicative tiers, not precise ranks.
Small samples: 14 to 22 appearances per player make per-90 rates noisy. Use the minimum-minutes setting.
Defenders have almost no goals or assists, so this data cannot evaluate them. They are excluded from recruitment lists.
No team names or match-level data. Teams are shown by ID, and there is no fatigue or workload analysis.
Workbook structure
Sheet	Purpose
Dashboard	Front page: headline cards, charts, team slicer and Team Spotlight panel
Team Comparison	Team totals and rates, ranked by goals per 1,000 minutes
Recruitment	Top 15 overall list and top 10 U23 list, ranked by Output per 90
Squad Usage	Count of full-match, regular and rotation players per team
Position Summary	PivotTable of players, goals, assists, average age and goal share by position
Position Chart	PivotChart (goals and assists by position) used on the Dashboard; can be hidden
Settings	The editable inputs that drive the formulas
Player data sheet	The source Table tblPlayers with calculated columns
Settings (inputs you can change)
Cell	Setting	Default	Effect
Settings!B1	Minimum minutes	1000	Players below it are flagged "No" and excluded from recruitment lists
Settings!B2	U23 age cutoff	23	Defines the U23 flag, Age Band and the U23 list
Settings!B3	Full-match threshold (min per appearance)	80	At or above it = "Full-match"
Settings!B4	Rotation threshold (min per appearance)	70	Below it = "Rotation"; between B4 and B3 = "Regular"

Inputs are formatted blue text on yellow. Everything else is formula-driven.

Player Table: tblPlayers

Calculated columns added to the original nine:

Column	Definition
Minutes per Appearance	MinutesPlayed / Appearances
G+A	Goals + Assists (Output Index)
Goals per 90	Goals / MinutesPlayed x 90
Output per 90	G+A / MinutesPlayed x 90
Meets Min Minutes	"Yes" if MinutesPlayed is at least Settings!B1
Age Band	"U23" up to Settings!B2, "24-30", or "31+"
Recruit Score / Recruit Rank	Output per 90 for non-defenders who meet the minimum minutes, plus a tiny row-based tie-breaker, then ranked
U23 Score / U23 Rank	Same as above, limited to players at or under the U23 cutoff
Usage Role	Full-match, Regular or Rotation, from minutes per appearance
Scorer Key	TeamID and Goals joined with a pipe character (for example T01|7); used to find a team's top scorer
Key definitions
Goals per 1,000 minutes: team goals / team minutes x 1,000. This normalizes for playing time and is the main team ranking metric.
Output per 90: (Goals + Assists) per 90 minutes played.
Forward share of goals: goals scored by forwards / team goals.
Minutes per appearance: a proxy for starter versus substitute usage, not fatigue.
Named range
SelTeam refers to the team dropdown on the Dashboard (cell B5). All Team Spotlight formulas use it.
How to use
Dashboard cards show league totals, average age, players meeting the minimum minutes, the top team and the top scorer.
Team slicer filters the position chart (and any PivotTable it is connected to). It does not affect formula-based cards or charts.
Team Spotlight: pick a team in the dropdown to see its goals, assists, average age, rate, rank and top scorer next to the league figures.
Recruitment: change Settings B1 and B2 to widen or narrow the lists. Read results as tiers.
Adding data: type new rows directly under the Table. Formulas, ranks and summaries extend automatically. Refresh PivotTables with Data > Refresh All.
Known checkpoint values (for verifying the build)
Check	Expected
Total goals / assists / minutes	269 / 350 / 158,771
League goals per 1,000 minutes	1.69
Players meeting 1,000 minutes	107
Players ranked in main recruitment list	96
Players ranked in U23 list	33
Usage roles (Full-match / Regular / Rotation)	40 / 36 / 44
Top team	T01 (34 goals, 2.52 per 1,000 minutes)
Top U23 prospect	Joel Kiptoo, T02 (0.70 output per 90)
Compatibility notes
MAXIFS requires Excel 2019 or Microsoft 365.
Table references such as tblPlayers[Goals] need the data to remain a real Excel Table. Column names containing symbols, such as G+A, need double brackets: tblPlayers[[G+A]].
If a lookup returns #N/A, check that each MATCH points at the correct rank column (Recruit Rank or U23 Rank).
Possible next steps
Add defensive stats (clean sheets, tackles, interceptions) to evaluate defenders.
Add match-level data to support squad rotation and workload analysis.
Replace team IDs with team names through a lookup table.
