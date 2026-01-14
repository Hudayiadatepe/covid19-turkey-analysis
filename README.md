# COVID-19 Turkey Data Analysis

A comprehensive data analysis project examining COVID-19 patterns in Turkey using Python, Pandas, and data visualization libraries.

## Project Overview

This project was developed to demonstrate data science and analytical skills for internship applications. It analyzes COVID-19 case data from Turkey to identify trends, patterns, and insights.

**Key Technologies:**
- Python 3.10+
- Pandas (data manipulation)
- Matplotlib & Seaborn (visualization)
- NumPy (numerical operations)

## Dataset

**Source:** Kaggle COVID-19 Dataset  
**Records:** 1,400+ daily observations  
**Period:** March 2020 - 2024  
**Variables:** Confirmed cases, deaths, recoveries, dates

## Analysis Components

### 1. Standard Analyses
- Total cases trend visualization
- Daily new cases with 7-day moving average
- Death statistics and Case Fatality Rate (CFR)
- Recovery rates over time
- Monthly aggregated statistics
- Correlation matrix of key metrics

### 2. Custom Analyses (Original Research)

#### Seasonal Pattern Analysis
**Research Question:** Does COVID-19 show seasonal behavior?

**Finding:** Strong seasonal variation detected, with Spring accounting for nearly 50% of all cases. This aligns with known respiratory virus patterns.

#### Weekday vs Weekend Reporting
**Research Question:** Do reported cases differ between weekdays and weekends?

**Finding:** Weekday cases are systematically higher than weekend cases (1.9% difference), likely due to reduced testing capacity on weekends rather than actual transmission differences.

#### Peak Month Identification
**Research Question:** Which months experienced the highest surge?

**Finding:** April, September, and October were the peak months, representing 28.9% of total cases. These likely correspond to different variant waves.

## Key Findings

1. **Seasonal Pattern:** Nearly 50% of cases occurred in Spring months
2. **Reporting Bias:** Weekday-weekend disparity suggests operational rather than epidemiological factors
3. **Concentrated Surges:** Three specific months drove the majority of cases
4. **Overall Impact:** CFR of 2.72%, recovery rate of 86.61%

## Technical Highlights

- Data cleaning and preprocessing (handling missing values, negative corrections)
- Feature engineering (daily calculations from cumulative data)
- Time series analysis and smoothing (7-day moving averages)
- Statistical grouping and aggregation
- Professional data visualization
- Correlation analysis

## Project Structure
```
covid19-turkey-analysis/
│
├── COVID19_Turkey_Analysis.ipynb    # Main analysis notebook
├── README.md                         # This file
└── data/                            # Dataset (not included in repo)
```

## How to Run

### Option 1: Google Colab (Recommended)
1. Open the notebook in Google Colab
2. Upload your COVID-19 dataset when prompted
3. Run all cells sequentially

### Option 2: Local Environment
```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch Jupyter
jupyter notebook COVID19_Turkey_Analysis.ipynb
```

## Challenges Faced

1. **Data Quality Issues:** Had to handle negative daily cases caused by retrospective corrections
2. **Network Issues:** Initial API data loading failed, switched to manual CSV upload
3. **Date Parsing:** Required error handling for inconsistent date formats

## Future Improvements

- Add predictive modeling (ARIMA, Prophet)
- Incorporate external data (temperature, mobility)
- Interactive dashboard with Streamlit
- Geographic analysis by province
- Comparison with other countries

## Skills Demonstrated

- Python programming
- Data manipulation with Pandas
- Statistical analysis
- Data visualization
- Critical thinking and pattern recognition
- Problem-solving and debugging
- Documentation and communication

## Author

**Hudayi Hamza Adatepe**  
Computer Engineering Student, 3rd Year  
Seeking Summer 2026 Internship

**Contact:**
- LinkedIn: www.linkedin.com/in/hüdayi-adatepe-9073121b8
- Email: dayihamza_60@hotmail.com
- GitHub: https://github.com/Hudayiadatepe

## License

This project is available for educational purposes.

## Acknowledgments

- Dataset: Our World in Data / Kaggle
- Inspiration: Real-world data science applications
- Tools: Google Colab, Python Data Science Stack
