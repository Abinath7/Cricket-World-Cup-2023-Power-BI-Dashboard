# ✅ ICC Cricket World Cup 2023 — Analytics Dashboard

## 📌 Project Title

ICC Cricket World Cup 2023 — Top Batting, Bowling & Match Summary Dashboard (Power BI)

## 📄 Project Description

This Power BI project provides a comprehensive analysis of the ICC Cricket World Cup 2023 tournament using data collected from ESPN Cricinfo. The dashboard visualizes top batting and bowling performances, team wins/losses, venue analytics, and detailed match summaries to help cricket analysts and fans explore tournament trends and player statistics.

The report is divided into five interactive pages, each focusing on different analytical perspectives: top performers, team performance, venue insights, match scorecards, and tournament highlights.

---

## 📊 Dashboard Pages & What They Present

### 1️⃣ Tournament Overview Dashboard

A high-level view featuring the Champions 2023 celebration and key metrics:

- **Total Matches by Venue**: Bar chart showing matches played at each venue (Ahmedabad, Bengaluru, Chennai, Delhi, Dharamshala, Kolkata, Lucknow, Pune, Wankhede, Hyderabad)
- **Total Wins by TeamName**: Comprehensive pie chart and bar chart showing:
  - India: 10 wins (20.83%)
  - Australia: 9 wins (18.75%) 
  - South Africa: 7 wins (14.58%)
  - New Zealand: 5 wins (10.42%)
  - Pakistan, Afghanistan, England: 4 wins each (8.33%)
  - Bangladesh, Netherlands, Sri Lanka: fewer wins
- **Total Matches**: Central KPI showing 48 total matches
- **Champions Image**: Australia team celebration with "CHAMPIONS 2023" banner

### 2️⃣ Batting Stats Dashboard

Comprehensive batting analysis with multiple visual perspectives:

- **Main KPIs**: Total 4s (2239) and Total 6s (644) prominently displayed
- **Top Performers Table**: Featuring players like:
  - V Kohli (IND): 765 runs, 90.31 strike rate
  - RG Sharma (IND): 597 runs, 125.94 strike rate  
  - R Ravindra (NZ): 578 runs, 106.44 strike rate
  - Q de Kock (SA): 594 runs, 107.02 strike rate
  - DJ Mitchell (NZ): 552 runs, 111.06 strike rate
  - DA Warner (AUS): 535 runs, 108.29 strike rate
- **100s by Player**: Pie chart showing centuries distribution among top players
- **50s by Player**: Pie chart showing half-centuries distribution  
- **4s by Player**: Line chart showing fours scored across tournament
- **6s by Player**: Line chart showing sixes scored across tournament

### 3️⃣ Best Bowling Stats Dashboard

Detailed bowling performance insights:

- **Total Wickets**: 690 wickets taken throughout tournament
- **Top Wicket Takers Table**: Including Mohammed Shami (IND), A Zampa (AUS), D Madushanka (SL), G Coetzee (SA), JJ Bumrah (IND), Shaheen Shah Afridi (PAK)
- **4 Wickets Haul by Player**: Pie chart showing 4-wicket hauls distribution
- **5 Wickets Haul by Player**: Pie chart showing 5-wicket hauls by Mohammed Shami, D Madushanka, and others
- **Sum of Economy by Player**: Bar chart comparing economy rates of top bowlers
- **Sum of Wickets by Player**: Horizontal bar chart ranking bowlers by total wickets
- **Detailed Stats Table**: Including innings, wickets, strike rate, and average for each bowler

---

## 🛠 Tools & Technologies Used

- **Microsoft Power BI Desktop** - Main dashboard creation tool
- **Power Query** - ETL and data cleaning from ESPN Cricinfo
- **DAX** - Custom measures and calculations
- **ESPN Cricinfo** - Primary data source for match data, scorecards, and statistics
- **Date Table** - For time intelligence and tournament timeline analysis

---

## ✨ Key Features

- **Tournament Overview**: 48 total matches analysis with venue distribution and team performance
- **Comprehensive Team Analysis**: Win distribution across all 10 participating teams with percentage breakdowns
- **Batting Leaderboards**: Top run-scorers with runs, strike rates, centuries, and half-centuries
- **Boundary Analysis**: Detailed 4s and 6s distribution across players and tournament progression
- **Bowling Excellence**: Complete wicket-taking analysis with 690 total wickets breakdown
- **Multi-Haul Tracking**: 4-wicket and 5-wicket hauls by individual players
- **Economy Analysis**: Bowling economy rates for top performers
- **Interactive Visuals**: Pie charts, bar charts, line graphs, and detailed statistical tables
- **Official ICC Branding**: Authentic ICC Men's Cricket World Cup 2023 theming and colors
- **Champions Celebration**: Australia's victory celebration prominently featured

---

## 📥 Data Sources & Collection (ESPN Cricinfo)

### Primary Data Sources:
- **Match Results** - Scorecards, team totals, match outcomes
- **Ball-by-Ball Data** - Detailed delivery information, runs, wickets, extras
- **Player Statistics** - Batting and bowling records, career stats
- **Team Information** - Squad details, team rankings, historical performance
- **Venue Details** - Ground information, capacity, pitch characteristics

### Suggested Data Structure:
```
data/
├── matches.csv          # Match metadata and results
├── batting_stats.csv    # Player batting performance per match
├── bowling_stats.csv    # Player bowling performance per match
├── ball_by_ball.csv     # Detailed ball-by-ball records
├── players.csv          # Player profiles and team assignments
├── teams.csv            # Team information and metadata
├── venues.csv           # Venue details and characteristics
└── points_table.csv     # Tournament standings progression
```

---

## 🎯 Key Performance Indicators (KPIs)

### Tournament Overview KPIs:
- **Total Matches**: 48 matches across 10 venues
- **Total Wins by Team**: India (10), Australia (9), South Africa (7), New Zealand (5)
- **Venue Distribution**: Matches spread across Ahmedabad, Bengaluru, Chennai, Delhi, Dharamshala, Kolkata, Lucknow, Pune, Wankhede, Hyderabad

### Batting Performance KPIs:
- **Total 4s**: 2,239 boundaries hit throughout tournament
- **Total 6s**: 644 sixes scored across all matches
- **Top Run Scorers**: V Kohli (765 runs), RG Sharma (597), R Ravindra (578), Q de Kock (594)
- **Strike Rates**: Range from 90.31 (V Kohli) to 125.94 (RG Sharma)
- **Centuries and Half-centuries**: Distribution tracked by pie charts

### Bowling Performance KPIs:
- **Total Wickets**: 690 wickets taken tournament-wide
- **Leading Wicket Takers**: Mohammed Shami (IND), A Zampa (AUS), D Madushanka (SL)
- **Multi-wicket Hauls**: 4-wicket and 5-wicket hauls tracked separately
- **Economy Analysis**: Comparative economy rates for top bowlers
- **Strike Rates and Averages**: Detailed bowling statistics including innings bowled

---

## 📊 Sample DAX Measures

```dax
// Tournament Overview Measures
Total_Matches = DISTINCTCOUNT(matches[MatchID])

Total_Wins = 
CALCULATE(
    COUNTROWS(matches),
    matches[Winner] = SELECTEDVALUE(teams[TeamName])
)

Win_Percentage = 
DIVIDE([Total_Wins], [Total_Matches]) * 100

// Batting Statistics Measures
Total_4s = SUM(batting_stats[Fours])

Total_6s = SUM(batting_stats[Sixes])

Player_Runs = SUM(batting_stats[Runs])

Strike_Rate = 
DIVIDE(
    SUM(batting_stats[Runs]), 
    SUM(batting_stats[Balls_Faced]) * 100, 
    0
)

Centuries_Count = 
CALCULATE(
    COUNTROWS(batting_stats),
    batting_stats[Runs] >= 100
)

Half_Centuries_Count = 
CALCULATE(
    COUNTROWS(batting_stats),
    batting_stats[Runs] >= 50 && batting_stats[Runs] < 100
)

// Bowling Statistics Measures
Total_Wickets = SUM(bowling_stats[Wickets])

Economy_Rate = 
DIVIDE(
    SUM(bowling_stats[Runs_Conceded]), 
    SUM(bowling_stats[Overs_Bowled]), 
    0
)

Four_Wicket_Hauls = 
CALCULATE(
    COUNTROWS(bowling_stats),
    bowling_stats[Wickets] >= 4 && bowling_stats[Wickets] < 5
)

Five_Wicket_Hauls = 
CALCULATE(
    COUNTROWS(bowling_stats),
    bowling_stats[Wickets] >= 5
)

Bowling_Average = 
DIVIDE(
    SUM(bowling_stats[Runs_Conceded]), 
    SUM(bowling_stats[Wickets]), 
    0
)
```

---

## ▶️ How to Use This Dashboard

### Getting Started:
1. **Data Setup**: Place ESPN Cricinfo CSV exports in the `data/` folder
2. **Power BI Setup**: Open Power BI Desktop and import data using Power Query
3. **Relationships**: Ensure proper relationships between matches, players, teams, and venues
4. **Date Table**: Mark your date table for time intelligence features

### Navigation Tips:
- Use team slicers to focus on specific teams' performance
- Filter by tournament stage to analyze group vs knockout performance
- Select individual matches to view detailed scorecards
- Compare players using the batting/bowling comparison charts

### Best Practices:
- Refresh data regularly if connected to live ESPN Cricinfo feeds
- Use bookmarks to save frequently accessed views
- Export key insights to PowerPoint for presentations

---

## 📈 Analysis Insights You Can Discover

- **Tournament Champions**: Australia's victory celebration and path to becoming Champions 2023
- **Venue Distribution**: How the 48 matches were distributed across 10 Indian venues
- **Team Dominance**: India leading with 10 wins, followed by Australia (9) and South Africa (7)
- **Batting Excellence**: V Kohli's tournament-leading 765 runs with exceptional consistency
- **Power Hitting**: RG Sharma's aggressive 125.94 strike rate vs V Kohli's steady 90.31
- **Boundary Analysis**: Distribution of 2,239 fours and 644 sixes across different players
- **Bowling Prowess**: 690 total wickets and how they were distributed among bowlers
- **Multi-wicket Specialists**: Players achieving 4 and 5-wicket hauls throughout the tournament
- **Economy Champions**: Which bowlers maintained the best economy rates under pressure
- **Tournament Progression**: How individual performance translated to team success

---

## 🎨 Design & Visual Style

The dashboard follows ICC Cricket World Cup 2023 official styling:
- **Primary Colors**: Deep navy blue and vibrant gold/orange accents
- **Card Design**: Clean, modern cards with subtle shadows for key metrics
- **Typography**: Bold headings for KPIs, readable fonts for detailed tables
- **Visual Hierarchy**: Prominent leaderboards with supporting trend charts
- **Interactive Elements**: Consistent slicer styling and hover effects

---

## 📝 Next Steps & Enhancements

**Immediate Additions Available:**
- Power BI theme JSON file with ICC WC 2023 colors
- Sample CSV data files for quick prototyping
- PBIX template with pre-built page layouts
- Documentation for ESPN Cricinfo data extraction methods

**Future Enhancements:**
- Real-time data refresh integration
- Predictive analytics for upcoming matches
- Player comparison across multiple tournaments
- Social media sentiment analysis integration

---

## 📄 License

This project is available under the MIT License. Please ensure compliance with ESPN Cricinfo's terms of use when collecting and using their data.

---

*This Power BI dashboard transforms ICC Cricket World Cup 2023 data from ESPN Cricinfo into actionable insights for cricket analysts, commentators, and passionate fans. Explore top batting and bowling performances, team dynamics, and venue characteristics all in one comprehensive analytical tool.*