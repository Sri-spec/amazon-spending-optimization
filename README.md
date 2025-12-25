# Amazon Household Spending Optimization

**A Lean Six Sigma Green Belt Data Analysis Project**

[![Data Analysis](https://img.shields.io/badge/Data%20Analysis-Statistics-blue)](https://github.com/Sri-spec/amazon-spending-optimization)
[![Six Sigma](https://img.shields.io/badge/Six%20Sigma-4.6%20Level-green)](https://github.com/Sri-spec/amazon-spending-optimization)
[![R](https://img.shields.io/badge/R-Statistical%20Analysis-276DC3)](https://github.com/Sri-spec/amazon-spending-optimization)

## 📊 Project Overview

This project applies Lean Six Sigma DMAIC methodology to optimize household Amazon spending patterns, achieving a 4.6 Sigma level process control while identifying actionable cost-saving opportunities across multiple family members and spending categories.

## 🎯 Research Question

**How can we optimize household Amazon spending patterns to achieve better budget control and identify actionable cost-saving opportunities across multiple family members and spending categories?**

## 📈 Key Findings

- **Process Performance**: Achieved 4.6 Sigma level (DPMO: 1,025.83)
- **High Variability Categories**: 
  - Toys: SD = $66.60, CV = 126.62%
  - Medication: CV = 111.16%
- **Top Spending Categories**: Electronics (25.1%) and Medication (24.6%) account for ~50% of total spending
- **Statistical Significance**: Chi-square test (p < 2.2e-16) revealed significant associations between family members and spending patterns
- **Monthly Average**: $198.65 across 11 months (Jan-Nov 2024)

## 📂 Dataset

- **Time Period**: January 2024 - November 2024 (11 months)
- **Observations**: 143 transactions
- **Variables**: 14 features
- **Categories**: Electronics, Medication, Toys, Cosmetics, Bath Products, Clothing, School Supplies
- **Family Members**: 4 individuals

## 🔬 Methodology

### DMAIC Framework

**Define**
- Established problem and goal statements
- Created operational definitions for spending metrics

**Measure**
- Current state analysis: $198.65 monthly average
- Data collection from Amazon purchase history
- Process mapping

**Analyze**
- Descriptive statistics and distribution analysis
- Shapiro-Wilk normality tests
- Correlation analysis across categories
- Chi-square test (X² = 1948.1, df = 18, p < 2.2e-16)
- Fisher's Exact Test (p = 2.692e-10)
- One-way ANOVA (p = 0.0897)
- Time-series trend analysis

**Improve**
- Developed targeted recommendations for high-variability categories
- Proposed budget allocation systems

**Control**
- Monitoring frameworks for sustained improvements
- Pre-approval thresholds for outlier purchases

## 📊 Statistical Analysis Highlights

### Distribution Patterns
- **Normal Distribution**: Clothing (p = 0.495), School Supplies (p = 0.337)
- **Non-Normal Distribution**: Cosmetics (p = 3.12e-09), indicating irregular spending
- **Right-skewed, Leptokurtic**: Most categories show frequent small purchases with occasional large outliers

### Spending Correlations
- Low correlations between categories indicate independence
- Enables targeted optimization without cascading effects across other spending areas

### Member Analysis
- **Highest Spender**: Smrithika ($935)
- **Lowest Spender**: Siddharth ($501)
- Significant variability in Siddharth's toy spending (outlier detected)

## 💡 Key Recommendations

### Recommendation 1: Toy Spending Control
**Root Cause**: Extreme variability (SD = $66.6) with sporadic large purchases

**Actions**:
- Implement monthly budget allocation system
- Pre-approval required for purchases > $20
- Split large purchases across months

**Control**: Monthly tracker with budget alerts

**Timeline**: 1-2 months for normalization

### Recommendation 2: School Supplies Management
**Root Cause**: Second-highest total spending ($537.43) with high standard deviation

**Actions**:
- Create bulk purchasing schedule aligned with school semesters
- Establish preferred supplier relationships for volume discounts
- Implement inventory management system

**Cost**: $50-100 for setup

**Timeline**: 1 month implementation

## 🛠️ Tools & Technologies

- **Statistical Analysis**: R Programming
- **Data Visualization**: R (ggplot2), Excel
- **Methodology**: Lean Six Sigma DMAIC
- **Presentation**: Microsoft PowerPoint
- **Data Source**: Amazon Purchase History

## 📁 Repository Contents

```
amazon-spending-optimization/
├── README.md
├── LSS_Green_Belt_StoryLine_DMARecommend_v2__3_-1__1_.pptx
└── UPLOAD_INSTRUCTIONS.md
```

## 🎓 Skills Demonstrated

- **Statistical Analysis**: ANOVA, Chi-square tests, correlation analysis, normality testing
- **Data Mining**: Pattern recognition, outlier detection, trend analysis
- **Process Improvement**: Six Sigma DMAIC methodology
- **Data Visualization**: Multi-dimensional spending analysis
- **Business Analytics**: Translation of statistical findings into actionable recommendations
- **Project Management**: End-to-end analytical project execution

## 📊 Key Metrics

| Metric | Value |
|--------|-------|
| Total Spending (11 months) | $2,185.21 |
| Monthly Average | $198.65 |
| DPMO | 1,025.83 |
| Sigma Level | 4.6 |
| Observations | 143 |
| Categories Analyzed | 7 |
| Statistical Tests | 5 |

## 🎯 Impact

This analysis demonstrates the power of applying rigorous statistical methods to personal finance data, transforming raw transaction records into strategic household financial management insights. The project achieved:

- **Quantified variability** across spending categories
- **Identified optimization opportunities** worth potential savings of 15-20% in high-variability categories
- **Created sustainable frameworks** for ongoing budget management
- **Established data-driven decision processes** for household purchasing

## 📝 Future Enhancements

- Predictive modeling for monthly spending forecasts
- Machine learning classification for spending pattern anomalies
- Dashboard development for real-time spending monitoring
- Integration with other household expense categories

## 📧 Contact

**Srividhya G Ammanur**
- GitHub: [@Sri-spec](https://github.com/Sri-spec)
- Email: sammanur@gmail.com
- LinkedIn: [Connect with me](https://www.linkedin.com/in/srividhya-ammanur)

## 📄 License

This project is available for educational and portfolio purposes.

---

*This project was completed as part of Lean Six Sigma Green Belt certification and demonstrates application of statistical analysis to real-world business problems in household budget optimization.*
