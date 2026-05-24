# Multi-Phase Data Analysis & ML Pipeline

A comprehensive data analysis and machine learning project analyzing user transaction behavior with merchants. This project consists of four analysis phases progressing from data cleaning to advanced machine learning insights.

## 📋 Project Overview

This repository contains a complete pipeline for analyzing user-merchant transaction data:

- **Phase 1**: Data Understanding & Cleaning
- **Phase 2**: Campaign Analysis  
- **Phase 3**: Machine Learning Pipeline (Feature Engineering, Clustering, Predictions, Advanced Analytics)

## 📁 Directory Structure

```
.
├── Data/                              # Input data (CSV files)
│   ├── transaction_info.xlsx - Sheet1.csv
│   ├── user_info.xlsx - Sheet1.csv
│   └── merchant_info.xlsx - Sheet1.csv
│
├── Data Structures/                   # Field definitions and data dictionaries
│   ├── fields.csv
│   ├── merchant_info.xlsx - Sheet1.csv
│   ├── transaction_info.xlsx - Sheet1.csv
│   └── user_info.xlsx - Sheet1.csv
│
├── Outputs/                           # Generated outputs from each phase
│   ├── Phase1/                        # Data cleaning outputs
│   │   ├── cleaned_txn.csv
│   │   ├── cleaned_user.csv
│   │   ├── cleaned_merch.csv
│   │   └── data_quality_report.txt
│   │
│   ├── Phase2/                        # Campaign analysis outputs
│   │
│   └── Phase3/                        # ML pipeline outputs
│       ├── Features/                  # Feature engineering outputs
│       ├── Unsupervised/              # Clustering & dimensionality reduction
│       ├── Supervised/                # Classification & prediction models
│       └── Advanced/                  # Advanced analytics & profiling
│
├── phase1_data_understanding_cleaning.ipynb
├── phase2_npu_cam_paign_analysis.ipynb
├── phase3_feature_engineering.ipynb
├── phase3_unsupervised.ipynb
├── phase3_supervised.ipynb
├── phase3_advanced.ipynb
└── README.md (this file)
```

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required libraries: pandas, numpy, scikit-learn, matplotlib, seaborn, scipy

### Installation

1. Clone or download this repository
2. Install required dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn scipy
   ```

3. Place input data files in the `Data/` directory (or they should already be there)

### Running the Pipeline

Execute the notebooks in order:

#### **Phase 1: Data Understanding & Cleaning**
```
phase1_data_understanding_cleaning.ipynb
```
- **Input**: `Data/*.csv` files
- **Output**: Cleaned CSV files in `Outputs/Phase1/`
- **Purpose**: Data exploration, quality assessment, and cleaning

#### **Phase 2: Campaign Analysis**
```
phase2_npu_cam_paign_analysis.ipynb
```
- **Input**: User and merchant data from `Data/`
- **Output**: Campaign insights in `Outputs/Phase2/`
- **Purpose**: Analyze customer segmentation and campaign opportunities

#### **Phase 3: Machine Learning Pipeline**

Run these notebooks sequentially:

1. **Feature Engineering** - `phase3_feature_engineering.ipynb`
   - **Input**: Cleaned data from Phase 1 (`Outputs/Phase1/cleaned_*.csv`)
   - **Output**: Features in `Outputs/Phase3/Features/`
   - **Purpose**: Create ML-ready features

2. **Unsupervised Learning** - `phase3_unsupervised.ipynb`
   - **Input**: Features from `Outputs/Phase3/Features/`
   - **Output**: Clusters & embeddings in `Outputs/Phase3/Unsupervised/`
   - **Purpose**: User segmentation via clustering and dimensionality reduction

3. **Supervised Learning** - `phase3_supervised.ipynb`
   - **Input**: Features + Unsupervised outputs
   - **Output**: Predictions in `Outputs/Phase3/Supervised/`
   - **Purpose**: Build classification/prediction models

4. **Advanced Analytics** - `phase3_advanced.ipynb`
   - **Input**: Outputs from all previous phases
   - **Output**: Advanced insights in `Outputs/Phase3/Advanced/`
   - **Purpose**: Generate final analytics, scores, and segment profiles

## 📊 Data Files

### Input Data (in `Data/` folder)
- **transaction_info.xlsx - Sheet1.csv**: Transaction records between users and merchants
- **user_info.xlsx - Sheet1.csv**: User demographics and attributes
- **merchant_info.xlsx - Sheet1.csv**: Merchant information and categories

### Output Files

**Phase 1 Outputs** (`Outputs/Phase1/`)
- `cleaned_txn.csv`: Cleaned transaction data
- `cleaned_user.csv`: Cleaned user data
- `cleaned_merch.csv`: Cleaned merchant data
- `data_quality_report.txt`: Data quality metrics and issues found

**Phase 3 Outputs** (`Outputs/Phase3/`)
- **Features/** - Feature matrices and metadata
- **Unsupervised/** - User clusters, PCA/t-SNE embeddings, cluster profiles
- **Supervised/** - Model predictions and evaluation metrics
- **Advanced/** - Segment profiles, scoring matrices, analytics reports

## 🔧 Configuration

Each notebook is configured with appropriate input/output paths:
- Input data path: `Data/`
- Cleaned data path: `Outputs/Phase1/`
- Feature output: `Outputs/Phase3/Features/`
- Model outputs: `Outputs/Phase3/[Unsupervised|Supervised|Advanced]/`

## 📝 Notes

- Always run Phase 1 before other phases
- Phase 2 can run independently of Phase 3
- Phase 3 must run in order: Feature Engineering → Unsupervised → Supervised → Advanced
- Check data quality report from Phase 1 before proceeding
- Each notebook includes visualization and analysis outputs

## 🤝 Contributing

For modifications or improvements, ensure:
1. Input/output paths remain consistent
2. Documentation is updated
3. All dependencies are specified

## 📄 License

[Specify license here]

---

**Last Updated**: May 2026
**Project Status**: Active
