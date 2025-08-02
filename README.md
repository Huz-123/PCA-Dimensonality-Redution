# PCA Dimensionality Reduction Projects

Welcome to the **PCA Dimensionality Reduction** repository! This project demonstrates how Principal Component Analysis (PCA) can be applied to real-world datasets to improve machine learning model performance and data visualization. The repository contains two hands-on projects using PCA:
- **Digits Dataset** (Handwritten digit recognition)
- **Heart Disease Dataset** (Health prediction)

## Table of Contents

- [Project Overview](#project-overview)
- [Contents](#contents)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

Principal Component Analysis (PCA) is a powerful technique for reducing the dimensionality of data. This repository explores its application in two scenarios:

1. **Digits Data Project:** 
   - Uses the popular handwritten digits dataset.
   - Applies PCA to visualize and classify digits efficiently.
   - Compares model performance before and after dimensionality reduction.

2. **Heart Disease Data Project:** 
   - Utilizes a heart failure prediction dataset ([source](https://www.kaggle.com/fedesoriano/heart-failure-prediction)).
   - Demonstrates outlier removal, encoding, scaling, and classification.
   - Shows how PCA impacts model accuracy and interpretability.

---

## Contents

- `PCA Dimentionality_Reduction_Digits_data_project_1.ipynb`:  
  Step-by-step notebook for loading, visualizing, and classifying handwritten digits with and without PCA.

- `PCA Dimensonality Redution_Heart_data_project_2.ipynb`:  
  Notebook for heart disease prediction, including:
    - Data cleaning (outlier removal)
    - Feature encoding and scaling
    - Model training (SVM, Logistic Regression, Random Forest)
    - Dimensionality reduction using PCA
    - Model comparison

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Huz-123/PCA-Dimensonality-Redution.git
   cd PCA-Dimensonality-Redution
   ```

2. **Install dependencies:**
   All notebooks use Python 3 and require common data science libraries.  
   You can install them via pip:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

---

## Usage

Open either notebook in Jupyter or Google Colab:

- For Digits Data:
  - Open `PCA Dimentionality_Reduction_Digits_data_project_1.ipynb`
  - Run all cells to see PCA applied to handwritten digits.

- For Heart Disease Data:
  - Download the dataset from [Kaggle](https://www.kaggle.com/fedesoriano/heart-failure-prediction) as `heart.csv`
  - Place `heart.csv` in the appropriate folder.
  - Open `PCA Dimensonality Redution_Heart_data_project_2.ipynb`
  - Run through the notebook to perform preprocessing, training, and analysis.

---

## Results

- **Digits Dataset:**  
  PCA helps visualize digit clusters and improves classification speed with minimal loss of accuracy.

- **Heart Disease Dataset:**  
  After outlier removal and feature engineering, PCA reduces complexity. Models (SVM, Logistic Regression, Random Forest) are evaluated before and after PCA to measure improvements.

---

## Contributing

Contributions are welcome! Please open issues or submit pull requests if you want to extend these projects, fix bugs, or improve documentation.

---

## License

This repository is released under the [MIT License](LICENSE).

---

## Credits

- Digits dataset: `scikit-learn`
- Heart disease dataset: [Kaggle](https://www.kaggle.com/fedesoriano/heart-failure-prediction)

---

Feel free to explore, modify, and apply these notebooks to your own datasets. For questions or suggestions, please open an issue in this repository.
