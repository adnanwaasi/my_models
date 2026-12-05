# my_models

A collection of standalone machine-learning and data-science practice notebooks, plus a minimal Flask starter. The notebooks cover classification, regression, clustering, dimensionality reduction, recommender systems and time-series forecasting, mostly with scikit-learn, statsmodels and Surprise.

## Contents

| File | What it covers |
| --- | --- |
| `Customer_churn.ipynb` | Telecom churn case study ("Neo"): pandas data manipulation, bar, histogram, scatter and box plots, linear regression (`MonthlyCharges ~ tenure`, RMSE), simple and multiple logistic regression, decision tree and random forest churn classifiers with confusion matrices and accuracy. |
| `Recommender_System.ipynb` | Movie recommender for the Netflix Prize dataset: parses `combined_data_1.txt`, drops rarely rated movies and inactive users (70th percentile cut-off), builds a user x movie pivot table, cross-validates Surprise `SVD` (RMSE/MAE) and recommends movies for one user. |
| `capstone project.ipynb` | Retail capstone. Part 1: Walmart weekly sales per store, seasonal decomposition and a `SARIMAX` forecast (one-step and dynamic predictions, RMSE, 12-step forecast). Part 2: RFM (recency, frequency, monetary) features for customer segmentation from the Online Retail dataset. |
| `cluster.ipynb` | Clustering exercises: K-Means on customer Age vs Spending Score with the elbow method (picks k = 4), agglomerative clustering on Iris, hierarchical dendrograms with SciPy, and an Apriori / association rules exercise (data loading only). |
| `19_11_2022_LDA.ipynb` | Linear Discriminant Analysis (8 components) on scikit-learn's digits dataset, followed by a decision tree classifier and an accuracy score. |
| `fashion_mnist.ipynb` | Empty placeholder (0 bytes). |
| `market.py` | Minimal Flask app ("Flask Market") with `/` and `/home` routes that render `home.html`. |
| `index.html` | Bootstrap 4 page for the Flask app (dark navbar with Home / Market / Login / Register links). |
| `home.html` | Contains only a stray shell error line, not a real template. |
| `frameworks.sh` | Installs the shared Python dependencies (see below). |

## Tech stack

Python, Jupyter, pandas, NumPy, Matplotlib, seaborn, scikit-learn, statsmodels, scikit-surprise, SciPy, Flask. `frameworks.sh` also installs PyTorch, torchvision, torch_geometric, transformers, TensorFlow (CUDA), OpenCV and the spaCy `en_core_web_sm` model for broader ML work.

## Setup

```bash
# general ML environment used by this repo
bash frameworks.sh

# extra packages used by the notebooks / Flask app that the script does not install
pip install pandas matplotlib seaborn statsmodels scikit-surprise flask jupyter
```

## Usage

### Notebooks

```bash
jupyter notebook
```

Open any notebook and run it top to bottom. The datasets are **not committed**. Each notebook expects its files next to it:

- `Customer_churn.ipynb`: `customer_churn.csv` (the notebook reads a Colab path, `/content/customer_churn (4).csv`, so update it)
- `Recommender_System.ipynb`: `combined_data_1.txt`, `movie_titles.csv` (Netflix Prize data)
- `capstone project.ipynb`: `Walmart (1).csv`, `OnlineRetail (3).csv`
- `cluster.ipynb`: `customers.csv`, `Retail.csv`
- `19_11_2022_LDA.ipynb`: no files needed (uses `sklearn.datasets.load_digits`)

### Flask app

`market.py` calls `render_template('home.html')`, so Flask looks for the template in a `templates/` folder. To run it:

```bash
mkdir -p templates
cp index.html templates/home.html
flask --app market run
```

Then open http://127.0.0.1:5000/.

## Known issues

- `fashion_mnist.ipynb` is empty, and `home.html` holds no real template content.
- `capstone project.ipynb` asks for interactive input (`input()` for the store ID and menu choice). Its final RFM menu loop refers to `ans` before defining it.
- In `cluster.ipynb`, the elbow-method cell uses `data1` before the cell that defines it, so run the cells out of order or move the definition up.
- Some notebooks use older library APIs (for example positional `sns.barplot(x, y)`, the `seaborn-pastel` style, and the `affinity=` argument to `AgglomerativeClustering`). These may need small updates on current versions.
