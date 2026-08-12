# Multi-Level Order Flow Imbalance and Market Cross-Impact Analysis

## Overview

This project implements a comprehensive quantitative analysis framework for studying **Order Flow Imbalance (OFI)** metrics and their predictive power in equity markets. It focuses on multi-level limit order book dynamics and cross-asset market impacts.

### Key Research Questions
- How does order flow imbalance at different price levels predict short-term price movements?
- What are the cross-impact effects between multiple stocks on the same exchange?
- How can machine learning techniques like PCA and Lasso regression improve predictive power?

---

## Key Features

✨ **Data Preprocessing**
- Automatic cleaning and validation of LOB data
- Handling of missing values and data quality issues
- Extraction of bid/ask prices and sizes across 5 levels

📊 **OFI Calculations**
- Multi-level Order Flow Imbalance computation
- Separate tracking of bid-side and ask-side OFI
- Principal Component Analysis (PCA) for integrated OFI metric

🔗 **Cross-Impact Analysis**
- Linear regression-based cross-impact coefficients
- Contemporaneous and lagged impact evaluation
- Predictive power assessment using Lasso CV

📈 **Visualization & Results**
- OFI trend plots for individual assets
- Cross-impact heatmaps
- Statistical summaries and performance metrics

---

## Directory Structure

```plaintext
.
├── Data/
│   ├── Raw Data/              # Original LOB data files (AAPL, AMGN, JPM, TSLA, XOM)
│   └── Processed Data/        # Cleaned datasets after preprocessing
├── Scripts/
│   └── blockhouse.py          # Main analysis pipeline
├── Notebook/
│   ├── blockhouse.py          # Script version
│   └── BLOCKHOUSE.ipynb       # Interactive Jupyter notebook
├── Result/
│   ├── Figures/               # Generated plots and visualizations
│   └── Result.md              # Analysis results summary
├── requirements.txt           # Python dependencies
├── README.md                  # This file
└── LICENSE                    # MIT License
```

---

## Installation

### Prerequisites
- Python 3.7+
- pip (Python package manager)

### Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Multi-Level-Order-Flow-Imbalance-And-Market-Cross-Impact
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

### Running the Analysis

Execute the main analysis pipeline:

```bash
python Scripts/blockhouse.py
```

The script will:
1. Preprocess raw LOB data
2. Calculate multi-level OFI metrics
3. Compute cross-impact coefficients
4. Generate visualizations
5. Output predictive performance metrics

### Using the Jupyter Notebook

For interactive exploration and visualization:

```bash
jupyter notebook Notebook/BLOCKHOUSE.ipynb
```

---

## Methodology

### 1. Order Flow Imbalance (OFI)

OFI at level i is calculated based on price movements:
- If bid price increases: OFI_bid = bid size
- If bid price unchanged: OFI_bid = change in bid size
- If bid price decreases: OFI_bid = -bid size

Similar logic applies to ask side OFI.

### 2. Integration with PCA

Multi-level OFI metrics (10 features across 5 levels) are integrated into a single metric using PCA:
- Captures the principal variation across all levels
- Reduces dimensionality while preserving predictive power

### 3. Cross-Impact Analysis

Cross-impact coefficients measured via linear regression:
- Dependent variable: Returns of stock j
- Independent variables: Integrated OFI of all stocks
- Identifies how each stock's OFI affects others' prices

### 4. Predictive Evaluation

Lasso CV regression to evaluate predictive power:
- Uses lagged OFI to predict current returns
- R² score indicates goodness of fit
- Cross-validation prevents overfitting

---

## Results

The analysis generates:
- **OFI Trends**: Time series visualization of order flow imbalance
- **Heatmaps**: Cross-impact coefficient matrix across 5 stocks
- **Performance Metrics**: R² scores for predictive models
- **Statistical Tables**: Summary statistics and coefficient values

See `Result/Result.md` for detailed findings.

---

## Data Format

### Input Data Requirements

Raw LOB data files should contain:
- `ts_event`: Timestamp of the event
- `bid_px_01` to `bid_px_05`: Bid prices at levels 1-5
- `bid_sz_01` to `bid_sz_05`: Bid sizes at levels 1-5
- `ask_px_01` to `ask_px_05`: Ask prices at levels 1-5
- `ask_sz_01` to `ask_sz_05`: Ask sizes at levels 1-5

### Sample Data

Sample data for 5 stocks (AAPL, AMGN, JPM, TSLA, XOM) is included in `Data/Raw Data/`.

---

## Dependencies

- **pandas** (≥1.3.0): Data manipulation and analysis
- **numpy** (1.21.0): Numerical computations
- **scikit-learn** (1.0.2): Machine learning and PCA
- **matplotlib** (≥3.4.0): Static plotting
- **seaborn** (≥0.11.2): Statistical data visualization

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests to improve the project.

---

## Author

**ICEFROG0296**

---

## Citation

If you use this code in your research, please cite:

```bibtex
@software{ofi_crossimpact_2025,
  author = {ICEFROG0296},
  title = {Multi-Level Order Flow Imbalance and Market Cross-Impact Analysis},
  year = {2025},
  url = {https://github.com/ICEFROG0296/Multi-Level-Order-Flow-Imbalance-And-Market-Cross-Impact}
}
