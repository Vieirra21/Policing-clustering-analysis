**Policing Data Clustering Analysis**

**Project Overview**

This project applies unsupervised machine learning techniques to identify patterns and relatively homogeneous groups within policing records. The analysis focuses on geographical and temporal characteristics using dimensionality reduction, clustering, and visualization techniques.

**Project objectives**

- Identify groups of similar policing records.
- Reduce feature dimensionality using Principal Component Analysis (PCA).
- Apply and evaluate K-Means clustering.
- Investigate geographical patterns using cluster analysis and UMAP visualization.

**Tools and Technologies**

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- UMAP

**Project Structure**

| Notebook | Description |
|---|---|
| `01_data_acquisition.ipynb` | Data acquisition, integration, cleaning, and exploratory analysis. |
| `02_data_pre-processing.ipynb` | Missing-value handling, feature engineering, encoding, and scaling. |
| `03_dimensionality_reduction.ipynb` | Principal Component Analysis and explained variance evaluation. |
| `04_clustering_analysis.ipynb` | Elbow Method, Silhouette Score, and K-Means clustering. |
| `05_cluster_interpretation.ipynb` | Geographical cluster interpretation and UMAP visualization. |

**Data Source**

The original policing dataset is available for download from the following source:

[Download the Policing Dataset](https://www.kaggle.com/center-for-policing-equity/data-science-for-good?select=ACS_variable_descriptions.csv)

The original dataset and intermediate CSV files are stored locally to reduce repository size and avoid unauthorized
redistribution of policing records.

**Project Execution**

The project can be executed using one of the following
development environments:

- Jupyter Notebook (recommended)
- JupyterLab
- Visual Studio Code with Python and Jupyter extensions
- Google Colab

**Installation**

Clone the repository or download it from GitHub.

Install the required Python libraries using: pip install -r requirements.txt

**Running the Notebooks**

1. Obtain and extract the original policing dataset into   the `policing_data` directory.
2. Open the project folder using your preferred notebook   environment.
3. Select a Python kernel with the required libraries installed.
4. Execute the notebooks sequentially from 01 to 05.
5. Use "Restart Kernel and Run All Cells" to ensure that   each notebook executes correctly.

Each notebook generates the CSV files required by the
subsequent stages of the analysis.
