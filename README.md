# ⚽ Football Match Prediction System

A machine learning project aimed at predicting football match outcomes at both club and international levels, including World Cup predictions.

## 📋 Project Overview

This project leverages FIFA player data to build predictive models for football match results. The system analyzes player attributes, team compositions, and historical data to forecast match outcomes.

### 🎯 Goals

- Predict match results (win/draw/loss)
- Estimate goal differences
- Analyze team strength based on player attributes
- Support predictions for both club-level and international tournaments (World Cup, continental cups)

## 📁 Project Structure

```
fifa/
├── data/
│   ├── players_15.csv              # Raw FIFA 15 player data
│   ├── players_15_cleaned.csv      # Cleaned dataset (generated)
│   ├── team_features.csv           # Team-level aggregated features (generated)
│   └── feature_summary.csv         # Feature documentation (generated)
├── outputs/                        # Visualization outputs
│   ├── 01_club_strength_overview.png
│   ├── 02_team_metrics_distribution.png
│   ├── 03_position_composition.png
│   ├── 04_top_clubs_position_composition.png
│   ├── 05_attack_defense_balance.png
│   ├── 06_top_clubs_radar_profile.png
│   ├── 07_specialized_skills_distribution.png
│   └── 08_features_correlation_matrix.png
├── data_cleaning.ipynb             # Data cleaning & EDA notebook
├── feature_engineering.ipynb       # Feature engineering notebook
├── requirements.txt                # Python dependencies
├── todolist.txt                    # Project progress tracker
└── README.md                       # This file
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- Required packages (see `requirements.txt`)

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd fifa
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `data_cleaning.ipynb` and run all cells to generate the cleaned dataset

5. Open `feature_engineering.ipynb` and run all cells to generate team features and visualizations

## 📊 Data Source

The dataset contains FIFA 15 player statistics including:
- **Player Info**: Name, age, nationality, club, position
- **Attributes**: Overall rating, potential, pace, shooting, passing, dribbling, defending, physic
- **Physical**: Height, weight, preferred foot, work rate
- **Skills**: Detailed skill ratings (crossing, finishing, heading, etc.)
- **Contract**: Join date, contract validity, value, wage

## 🔧 Data Cleaning Process

The `data_cleaning.ipynb` notebook performs:

1. **Missing Value Handling**
   - Identifies columns with missing data
   - Drops columns with >90% missing values
   - Imputes numeric columns with median
   - Imputes categorical columns with mode

2. **Data Quality**
   - Removes duplicate records
   - Eliminates irrelevant columns
   - Handles outliers with visualization

3. **Feature Engineering**
   - Extracts main player position
   - Converts date formats
   - Creates derived features

4. **Exploratory Data Analysis**
   - Player age distribution
   - Overall rating analysis
   - Skills correlation
   - Nationality and club analysis
   - Position-based performance metrics

## 📈 Visualizations

The notebook includes comprehensive visualizations:
- Distribution plots (histograms, boxplots)
- Correlation heatmaps
- Bar charts for top players/clubs/nations
- Skill comparison charts
- Position-based analysis

## 🗺️ Roadmap

See `todolist.txt` for detailed progress tracking.

### Completed ✅
- [x] Data acquisition
- [x] Data cleaning pipeline
- [x] Exploratory data analysis
- [x] Data visualization
- [x] Feature engineering (team-level aggregation) - **COMPLETED & FIXED**
  - Team strength metrics (mean, max, min, std)
  - Position-based composition features
  - Attack vs defense balance features
  - Specialized skill features (aerial, speed, technical, mental, defensive)
  - 8 comprehensive visualizations
  - Team features dataset (team_features.csv)
  - Feature documentation (feature_summary.csv)

### In Progress 🚧
- [ ] Historical match data collection

### Planned 📅
- [ ] Advanced feature engineering (form, head-to-head, etc.)
- [ ] Model development (classification & regression)
- [ ] Model training and validation
- [ ] Hyperparameter tuning
- [ ] Model evaluation metrics
- [ ] Prediction API development
- [ ] Web interface deployment

## 🔧 Feature Engineering

The `feature_engineering.ipynb` notebook performs comprehensive team-level feature creation:

### 1. Team Strength Metrics
- **Aggregation**: Player-level data → Club-level statistics
- **Metrics**: Mean, max, min, std for overall, potential, age
- **Core Skills**: Pace, shooting, passing, dribbling, defending, physic
- **Financial**: Total/mean value and wage per club

### 2. Position-Based Composition
- **Categories**: Goalkeeper, Defense, Midfield, Attack
- **Features**: Count per position group
- **Balance Metrics**: Position balance score, attack/defense ratio

### 3. Attack vs Defense Balance
- **Attack Strength**: Composite score from pace, shooting, dribbling, positioning
- **Defense Strength**: Composite score from defending, tackling, interceptions
- **Balance Features**: Attack-defense difference and ratio

### 4. Specialized Skills
- **Aerial Ability**: Heading, jumping, strength
- **Speed Ability**: Acceleration, sprint speed, agility
- **Technical Ability**: Dribbling, ball control, curve
- **Mental Ability**: Vision, composure, positioning
- **Defensive Ability**: Marking, standing tackle, sliding tackle

### 5. Visualizations
The notebook generates 8 comprehensive visualizations:
1. Club strength overview (top 20 by various metrics)
2. Team metrics distribution (histograms with KDE)
3. Position composition analysis (pie charts, stacked bars)
4. Top clubs position composition (stacked bar chart)
5. Attack vs defense balance (scatter + histograms)
6. Top clubs radar profile (multi-dimensional comparison)
7. Specialized skills distribution (histograms)
8. Features correlation matrix (heatmap)

### Generated Datasets
- **`data/team_features.csv`**: Complete team-level feature dataset (50+ features per club)
- **`data/feature_summary.csv`**: Feature documentation with statistics
- **`outputs/`**: 8 visualization files for better understanding

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is for educational purposes.

## 📧 Contact

For questions or suggestions, please open an issue.

---

**Note**: This project is under active development. More features and models will be added progressively.
