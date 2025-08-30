# DoW Attack Detection in Serverless Systems

This project implements and compares machine learning models to detect Denial of Wallet (DoW) attacks in serverless computing environments. The study compares the performance of Decision Trees vs Neural Networks for cybersecurity threat detection.

For further information, read my thesis

## 🎯 Project Overview

This research project focuses on detecting DoW attacks targeting serverless systems by analyzing network traffic patterns and system metrics. The project implements two different machine learning approaches:

- **Decision Tree Classifier**: Traditional tree-based algorithm for interpretable attack detection
- **Neural Network**: Deep learning approach for complex pattern recognition

## 📁 Project Structure

```
├── Datasets/
│   └── .gitkeep                # Placeholder for raw and processed datasets
├── Databases/
│   └── GeoLite2-Country.mmdb   # Geographic database for IP analysis
├── Model/
│   ├── data_processing.ipynb   # Data preprocessing and cleaning
│   └── dt_nn.ipynb            # Decision Tree vs Neural Network comparison
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation
```

## 🛠️ Requirements

- **Python 3.8+**
- **Jupyter Notebook** or **VS Code** with Jupyter extension
- **Git** (for version control)

## 📦 Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <repository-name>
   ```

2. **Install required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install manually:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn imbalanced-learn tensorflow numpy geoip2
   ```

## 🚀 Usage

### Running the Analysis

1. **Open the project** in VS Code or launch Jupyter Notebook
2. **Execute notebooks in order:**
   - First: `Model/data_processing.ipynb` (data preprocessing and feature engineering)
   - Then: `Model/dt_nn.ipynb` (Decision Tree vs Neural Network comparison)
3. **Run each cell sequentially** to reproduce the complete analysis

**Note**: Make sure to place your raw dataset in the `Datasets/` folder before running the preprocessing notebook.

**Note**: `Dataset used for the project: Jose Manuel Ortega Candel, Francisco Jos ́e Mora Gimeno e Higinio Mora Mora.
“Generation of a dataset for DoW attack detection in serverless architectures”. En: Data in Brief 52 (2024), pag. 109921. issn: 2352-3409. doi: https://doi.org/10.1016/j.dib.2023.109921. url: https://www.sciencedirect.com/science/article/pii/S2352340923009605.`

### Data Requirements

- **Raw Dataset**: Place your CSV file with network traffic data in `Datasets/` folder
- **Expected Columns**: The dataset should contain IP addresses, timestamps, VM categories, function triggers, and bot labels
- **GeoLite2 Database**: Download the latest GeoLite2-Country.mmdb from MaxMind and place it in `Databases/`

### Troubleshooting

- **Notebook Execution**: Never run `.ipynb` files directly with `python`. Use Jupyter Notebook/Lab or VS Code
- **Column Errors**: If you get "string to float" conversion errors, ensure only numeric columns are selected for modeling
- **Missing Dependencies**: Install `geoip2` library: `pip install geoip2`

### Expected Output

The analysis will generate:
- **Performance metrics** (accuracy, precision, recall, F1-score)
- **ROC curves** comparing both models
- **Confusion matrices** for attack detection visualization
- **Feature importance analysis** for interpretability

## 📊 Model Comparison

| Metric | Decision Tree | Neural Network |
|--------|---------------|----------------|
| Interpretability | High | Low |
| Training Speed | Fast | Moderate |
| Feature Selection | Built-in | Manual |
| Overfitting Risk | High | Moderate |

## 🔬 Key Features

- **Data Preprocessing**: Automated cleaning and feature engineering with GeoIP country mapping
- **Feature Selection**: Mutual information-based feature ranking for optimal attack detection
- **Class Balancing**: RandomOverSampler for handling imbalanced attack/normal traffic datasets
- **Model Evaluation**: Comprehensive metrics and visualizations comparing both approaches
- **Geographic Analysis**: IP-based country mapping using MaxMind GeoLite2 database
- **English Documentation**: All code comments and outputs translated to English for international collaboration


## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 References

- [Scikit-learn Documentation](https://scikit-learn.org/)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [MaxMind GeoIP2 Python API](https://geoip2.readthedocs.io/)
- [Imbalanced-learn Documentation](https://imbalanced-learn.org/)
- [Serverless Security Best Practices](https://owasp.org/www-project-serverless-security/)
