# 🏦 SBA Loan Default Prediction

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> Predicting Small Business Administration (SBA) 7(a) loan defaults using machine learning to help lenders make better lending decisions and reduce taxpayer losses.

## 📊 Project Overview

This project analyzes **55,000+ SBA 7(a) loans** to predict which loans are likely to default. Using economic indicators, business characteristics, and loan details, the model achieves **81% ROC-AUC score** in identifying high-risk loans.

### 🎯 Key Features

- **Comprehensive Data Integration**: SBA loan data, FRED economic indicators, Census business statistics
- **Advanced ML Pipeline**: Feature engineering, gradient boosting classifier, hyperparameter optimization
- **Interactive Prediction Tool**: Real-time loan default risk assessment
- **Insightful Visualizations**: Exploratory data analysis with clear, professional charts
- **Business Impact**: Identifies factors that reduce default risk by up to 40%

## 🔍 Research Questions

1. What factors predict whether an SBA loan will default?
2. Do economic conditions at loan approval affect default rates?
3. How do default rates vary by business age, loan size, and geography?
4. Can we build a model to identify high-risk loans early?

## 📈 Key Findings

- **Interest Rates**: Loans with rates >7% have 35% higher default rates
- **Business Age**: New businesses (<2 years) default 2.3x more often
- **Loan Size**: Medium loans ($50K-$150K) have the lowest default rates
- **Economic Impact**: Unemployment rate strongly correlates with defaults (ρ=0.45)
- **Geographic Patterns**: Default rates vary 15-25% across states

## 🛠️ Technologies Used

### Data & Analysis
- **Python 3.8+**: Core programming language
- **Pandas & NumPy**: Data manipulation and numerical computing
- **Scipy**: Statistical analysis and hypothesis testing

### Machine Learning
- **Scikit-learn**: Model building and evaluation
- **Gradient Boosting Classifier**: Primary ML algorithm (ROC-AUC: 0.81)
- **LabelEncoder**: Categorical variable encoding

### Visualization
- **Matplotlib & Seaborn**: Statistical visualizations
- **Interactive plots**: Trend analysis and correlation heatmaps

### Data Sources
- **FRED API**: Federal Reserve Economic Data (unemployment, GDP, inflation)
- **Census Bureau API**: Business demographics by state
- **Google Gemini AI**: Data enrichment and analysis assistance

## 📁 Project Structure

```
SBA-Loan-Default-Prediction/
│
├── SBA_Loan_Default_Prediction.ipynb    # Main analysis notebook
├── README.md                             # Project documentation
├── requirements.txt                      # Python dependencies
├── .gitignore                           # Git ignore rules
│
└── data/                                # (Not included - see Data Sources)
    └── README.md                        # Data acquisition instructions
```

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8 or higher
Jupyter Notebook or Google Colab
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/SBA-Loan-Default-Prediction.git
cd SBA-Loan-Default-Prediction
```

2. **Install required packages**
```bash
pip install -r requirements.txt
```

3. **Set up API keys** (Optional - required for data fetching)
   - FRED API: [Get key here](https://fred.stlouisfed.org/docs/api/api_key.html)
   - Census API: [Get key here](https://api.census.gov/data/key_signup.html)
   - Gemini AI: [Get key here](https://ai.google.dev/)

4. **Run the notebook**
```bash
jupyter notebook SBA_Loan_Default_Prediction.ipynb
```

   *OR use Google Colab* (recommended - no setup required):
   - Upload the notebook to [Google Colab](https://colab.research.google.com/)
   - Store API keys in Colab Secrets

## 💡 Usage

### Interactive Loan Prediction

The notebook includes an interactive prediction tool:

```python
predict_loan()
```

**Input your loan details:**
- Loan Amount
- SBA Guarantee Amount
- Interest Rate
- Jobs Supported
- Business Type & Age
- State

**Get instant results:**
- Default probability
- Risk level (LOW/MODERATE/ELEVATED/HIGH)
- Key risk factors

### Example Output

```
============================================================
📊 PREDICTION RESULTS
============================================================

   Paid in Full:  98.2%
   Default:       1.8%

   🟢 LOW RISK
   
   Loan: $10,000 | INDIVIDUAL | NY
   SBA Guarantee: $5,000 (50%)
   Business: Existing or more than 2 years old
============================================================
```

## 📊 Model Performance

| Metric | Score |
|--------|-------|
| **ROC-AUC** | 0.8100 |
| **Accuracy** | ~76% |
| **Precision** | ~72% |
| **Recall** | ~68% |

**Feature Importance (Top 5):**
1. Guarantee Ratio (18.2%)
2. Interest Rate (15.7%)
3. Loan Amount (14.3%)
4. Business Age (12.8%)
5. Economic Indicators (11.5%)

## 📚 Methodology

### 1. Data Collection & Integration
- SBA 7(a) loan records (2019-2025)
- Economic indicators via FRED API
- Business demographics via Census API

### 2. Data Preprocessing
- Handled 55,000+ loan records
- Created derived features (guarantee ratio, loan size categories)
- Encoded categorical variables
- Merged economic context for each loan

### 3. Exploratory Data Analysis
- Statistical testing (chi-square, t-tests, correlation analysis)
- Distribution analysis by default status
- Geographic and temporal pattern identification

### 4. Machine Learning Pipeline
- Feature engineering (17 predictive features)
- Train-test split (80/20) with stratification
- Gradient Boosting Classifier optimization
- Model evaluation and validation

### 5. Insights & Recommendations
- Identified high-risk loan profiles
- Quantified impact of economic conditions
- Created actionable business recommendations

## 🎓 Learning Outcomes

This project demonstrates proficiency in:

✅ **Data Integration**: Multi-source API data collection and merging  
✅ **Statistical Analysis**: Hypothesis testing and correlation analysis  
✅ **Machine Learning**: Classification models and performance optimization  
✅ **Feature Engineering**: Creating meaningful predictive variables  
✅ **Data Visualization**: Professional charts and insights communication  
✅ **Business Analytics**: Translating technical findings to business value  
✅ **Python Programming**: Pandas, Scikit-learn, API integration  
✅ **Problem Solving**: End-to-end analytical solution development  

## 🔮 Future Enhancements

- [ ] Deploy as web application using Streamlit/Flask
- [ ] Add time-series forecasting for default trends
- [ ] Implement advanced models (XGBoost, Neural Networks)
- [ ] Create automated monthly report generation
- [ ] Build dashboard for real-time monitoring
- [ ] Add industry-specific risk models

## 👤 Author

**Your Name**
- 📧 Email: your.email@example.com
- 💼 LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
- 🌐 Portfolio: [yourwebsite.com](https://yourwebsite.com)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **U.S. Small Business Administration** for loan data
- **Federal Reserve Economic Data (FRED)** for economic indicators
- **U.S. Census Bureau** for business demographics
- **Case Western Reserve University** - Dealing with Data course
- **Google Gemini AI** for analysis assistance

## 📞 Contact

Have questions or suggestions? Feel free to:
- Open an issue
- Submit a pull request
- Reach out via email or LinkedIn

---

⭐ **If you found this project helpful, please consider giving it a star!** ⭐
