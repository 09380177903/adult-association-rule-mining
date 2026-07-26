
Association Rule Mining on the Adult Dataset
This project explores the Adult dataset and applies association rule mining to identify frequent itemsets and discover relationships between attributes.

Overview
The main workflow is implemented in a Jupyter notebook and includes loading the Adult dataset, preprocessing the data, discretizing numerical features using binning, encoding categorical variables, and extracting association rules.

Project Structure
text
.
├── data/
│   └── adult.csv
├── dist/
│   └── adult_preprocessed.csv
├── notebooks/
│   └── explore.ipynb
├── outputs/
│   ├── freq_itemsets.txt
│   └── rules.txt
├── README.md
└── requirements.txt
Files
.notebooks/explore.ipynb: Main notebook containing data exploration and mining.
.data/adult.csv: Original dataset.
.dist/adult_preprocessed.csv: Preprocessed dataset.
.outputs/freq_itemsets.txt: Generated frequent itemsets.
.outputs/rules.txt: Generated association rules.
Requirements
The project uses pandas, numpy, matplotlib, and seaborn. You can install them using the requirements.txt file.

Notes
The original notebook code is preserved. The folder structure is organized to keep the notebook’s relative paths working correctly.