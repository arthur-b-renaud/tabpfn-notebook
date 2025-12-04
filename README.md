# TabPFN Showcase: Zero-Tuning Machine Learning for Tabular Data

A comprehensive demonstration of **TabPFN** (Tabular Prior-Data Fitted Network) - a revolutionary transformer-based model that requires **zero hyperparameter tuning** and delivers excellent performance out-of-the-box on small to medium-sized tabular datasets.

## 🎯 What is TabPFN?

TabPFN is a pre-trained transformer model specifically designed for tabular data. Unlike traditional ML models (XGBoost, Random Forest, etc.) that require extensive hyperparameter tuning, TabPFN:

- ✅ **Zero hyperparameter tuning** - Works great with default settings
- ✅ **Pre-trained on diverse tabular data** - Leverages transfer learning
- ✅ **Fast inference** - Optimized for small datasets (< 1000-2000 samples)
- ✅ **Handles classification and regression** - Binary, multiclass, and regression tasks
- ✅ **No feature engineering required** - Works directly on raw features

## 📓 Notebooks Overview

This repository contains **3 comprehensive notebooks** demonstrating TabPFN's capabilities across different scenarios:

### 1. 📊 [The Life Saver](notebooks/01_heart_disease_binary.ipynb) - Binary Classification
**Dataset**: Heart Disease UCI  
**Task**: Predict presence of heart disease  
**Why it's cool**: Medical datasets are often small (limited patient data), making them perfect for TabPFN's strengths.

**Key Visualizations**:
- ROC curves comparison (TabPFN vs XGBoost)
- Accuracy and AUC metrics

### 2. 🎯 [The Multiclass Challenge](notebooks/02_dry_bean_multiclass.ipynb) - Multiclass Classification
**Dataset**: Dry Bean / Wine Dataset  
**Task**: Classify multiple types of beans/wines based on features  
**Why it's cool**: Demonstrates TabPFN's ability to handle complex decision boundaries in multiclass problems.

**Key Visualizations**:
- Side-by-side confusion matrices
- Classification reports
- Accuracy comparison

### 3. 📈 [The Forecaster](notebooks/03_climate_timeseries_reg.ipynb) - Time Series Regression
**Dataset**: Synthetic temperature time series  
**Task**: Predict future temperature values using lag features  
**Why it's cool**: Shows how to transform time series into tabular format and use TabPFN for forecasting without ARIMA or LSTM.

**Key Visualizations**:
- Actual vs Predicted plots
- Scatter plots (Predicted vs Actual)
- RMSE, MAE, and R² metrics

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/tabpfn-showcase.git
cd tabpfn-showcase

# Install dependencies
pip install -r requirements.txt
```

### Running the Notebooks

1. **Google Colab** (Recommended):
   - Upload any notebook to [Google Colab](https://colab.research.google.com/)
   - Run all cells - dependencies are installed automatically

2. **Local Jupyter**:
   ```bash
   jupyter notebook notebooks/01_heart_disease_binary.ipynb
   ```

### Requirements

- Python 3.8+
- See `requirements.txt` for full list of dependencies

## 📊 Results Highlights

Each notebook compares TabPFN (zero tuning) against XGBoost (default configuration):

| Notebook | Task | TabPFN Advantage |
|----------|------|------------------|
| Heart Disease | Binary Classification | Excellent ROC-AUC with zero tuning |
| Dry Bean | Multiclass Classification | Handles complex boundaries natively |
| Climate Forecast | Time Series Regression | Competitive RMSE without hyperparameter search |

## 🗄️ Database Integration

Each notebook includes a **PostgreSQL connection template** (commented out by default) that allows you to:

- Connect to your own PostgreSQL database
- Load custom datasets
- Apply TabPFN to your real-world data

Simply uncomment the database connection section in any notebook and configure your connection parameters.

## 🎨 Visualizations

All notebooks include **publication-ready visualizations** using Seaborn and Matplotlib:

- Beautiful color schemes optimized for presentations
- Professional formatting suitable for LinkedIn posts
- Clear comparisons between TabPFN and baseline models

## 📚 Key Takeaways

1. **TabPFN excels on small datasets** (< 1000-2000 samples) where traditional ML requires extensive tuning
2. **Zero hyperparameter tuning** saves significant time and computational resources
3. **Works across multiple problem types**: binary classification, multiclass, and regression
4. **Easy to use**: Simple API similar to scikit-learn

## 🔗 Resources

- [TabPFN Paper](https://arxiv.org/abs/2207.01848)
- [TabPFN GitHub](https://github.com/automl/TabPFN)
- [TabPFN Documentation](https://github.com/automl/TabPFN)

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Made with ❤️ to showcase the power of zero-tuning machine learning**
