# OMLE Models

A notebook collection of classical machine learning models in OMLE format.
Each notebook loads data, fits and evaluates a model, exports an OMLE file,
displays its interactive graph and checks runtime predictions against the
fitted model.

## Run locally

Use Python 3.10 or newer. From this repository:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open a notebook and run all cells from a fresh kernel. Select the environment
where the requirements were installed. No installation of this repository is needed.
The embedded OMLE viewer is interactive in a running notebook; GitHub previews
do not execute its JavaScript.

Restart the kernel after changing dependencies.

## Additional framework dependencies

The base `requirements.txt` covers scikit-learn and statsmodels. For boosting
and Spark, install the matching requirements file in the same environment as
your kernel.

```sh
# XGBoost and LightGBM
python -m pip install -r requirements-boosting.txt

# Spark ML (PySpark 3.5 or 4.x)
python -m pip install -r requirements-spark.txt
```

The Spark notebooks use Java 17 with `JAVA_HOME` configured and a local Spark
session; each aligns Python workers with the kernel interpreter and stops Spark
at the end. See the [PySpark installation guide](https://spark.apache.org/docs/latest/api/python/getting_started/install.html).
The Spark DataFrame workflows are validated with **PySpark 4.3.0**, Python 3.11,
and Java 17. Checks include export, structural validation,
viewer generation, native/OMLE prediction parity, and missing/unseen-category
probes for the mixed-type recipes. PySpark 4.3 requires Python 3.11 or newer.
Notebook outputs are cleared for Git; run the cells to generate results locally.
Training results can vary between Spark versions; each export is compared with
its own native fitted model.

On macOS, LightGBM needs the OpenMP runtime (`brew install libomp`); see the
[LightGBM installation instructions](https://github.com/lightgbm-org/LightGBM/blob/main/python-package/README.rst).

## Examples

| Task | Dataset | Framework | Model | Notebook | Viewer |
| --- | --- | --- | --- | --- | --- |
| Binary classification | Breast Cancer Wisconsin | scikit-learn | StandardScaler + LogisticRegression | [Open notebook](notebooks/classification/breast-cancer/sklearn-logistic-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fbreast-cancer%2Fsklearn-logistic-regression.omle) |
| Binary classification | Breast Cancer Wisconsin | XGBoost | XGBClassifier | [Open notebook](notebooks/classification/breast-cancer/xgboost-classifier.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fbreast-cancer%2Fxgboost-classifier.omle) |
| Binary classification | Breast Cancer Wisconsin | LightGBM | LGBMClassifier | [Open notebook](notebooks/classification/breast-cancer/lightgbm-classifier.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fbreast-cancer%2Flightgbm-classifier.omle) |
| Binary classification | Breast Cancer Wisconsin | Spark ML | VectorAssembler + StandardScaler + LogisticRegression | [Open notebook](notebooks/classification/breast-cancer/spark-logistic-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fbreast-cancer%2Fspark-logistic-regression.omle) |
| Binary classification | Breast Cancer Wisconsin | statsmodels | Logit | [Open notebook](notebooks/classification/breast-cancer/statsmodels-logit.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fbreast-cancer%2Fstatsmodels-logit.omle) |
| Multiclass classification | Iris | scikit-learn | RandomForestClassifier | [Open notebook](notebooks/classification/iris/sklearn-random-forest.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Firis%2Fsklearn-random-forest.omle) |
| Multiclass classification | Wine | scikit-learn | StandardScaler + LogisticRegression | [Open notebook](notebooks/classification/wine/sklearn-logistic-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fwine%2Fsklearn-logistic-regression.omle) |
| Regression | Diabetes | scikit-learn | StandardScaler + Ridge | [Open notebook](notebooks/regression/diabetes/sklearn-ridge.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fregression%2Fdiabetes%2Fsklearn-ridge.omle) |
| Regression | Diabetes | scikit-learn | RandomForestRegressor | [Open notebook](notebooks/regression/diabetes/sklearn-random-forest.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fregression%2Fdiabetes%2Fsklearn-random-forest.omle) |
| Regression | Auto MPG | statsmodels | OLS with 95% confidence and prediction intervals | [Open notebook](notebooks/regression/auto-mpg/statsmodels-ols.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fregression%2Fauto-mpg%2Fstatsmodels-ols.omle) |
| Count regression | Bike Sharing | statsmodels | Poisson GLM | [Open notebook](notebooks/regression/bike-sharing/statsmodels-poisson-glm.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fregression%2Fbike-sharing%2Fstatsmodels-poisson-glm.omle) |
| Clustering | Synthetic blobs | scikit-learn | StandardScaler + KMeans | [Open notebook](notebooks/clustering/blobs/sklearn-kmeans.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclustering%2Fblobs%2Fsklearn-kmeans.omle) |
| Binary classification (mixed types) | Titanic | scikit-learn | ColumnTransformer (SimpleImputer + StandardScaler, OneHotEncoder) + LogisticRegression | [Open notebook](notebooks/classification/titanic/sklearn-mixed-logistic-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Ftitanic%2Fsklearn-mixed-logistic-regression.omle) |
| Binary classification (mixed types) | Adult Census Income | scikit-learn | ColumnTransformer (SimpleImputer + StandardScaler, OneHotEncoder) + LogisticRegression | [Open notebook](notebooks/classification/adult/sklearn-mixed-logistic-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fadult%2Fsklearn-mixed-logistic-regression.omle) |
| Regression (mixed types) | Ames Housing | scikit-learn | ColumnTransformer (SimpleImputer + StandardScaler, OneHotEncoder) + Ridge | [Open notebook](notebooks/regression/ames-housing/sklearn-mixed-ridge.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fregression%2Fames-housing%2Fsklearn-mixed-ridge.omle) |
| Binary classification (mixed types) | Titanic | Spark ML | Imputer + StringIndexer + OneHotEncoder + VectorAssembler + StandardScaler + LogisticRegression | [Open notebook](notebooks/classification/titanic/spark-mixed-logistic-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Ftitanic%2Fspark-mixed-logistic-regression.omle) |
| Binary classification (mixed types) | Adult Census Income | Spark ML | Imputer + StringIndexer + OneHotEncoder + VectorAssembler + RandomForestClassifier | [Open notebook](notebooks/classification/adult/spark-mixed-random-forest.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fclassification%2Fadult%2Fspark-mixed-random-forest.omle) |
| Regression (mixed types) | Ames Housing | Spark ML | Imputer + StringIndexer + OneHotEncoder + VectorAssembler + StandardScaler + LinearRegression | [Open notebook](notebooks/regression/ames-housing/spark-mixed-linear-regression.ipynb) | [View model](https://openmle.github.io/playground/viewer.html?model=https%3A%2F%2Fgithub.com%2Fopenmle%2Fomle-models%2Fraw%2Frefs%2Fheads%2Fmain%2Fmodels%2Fregression%2Fames-housing%2Fspark-mixed-linear-regression.omle) |

## Data and artifacts

Datasets are loaded through their library or original public source; no dataset
copies are stored here. Each notebook documents attribution and licensing.
External downloads should use stable versions and checksums, with caches excluded
from Git.

The statsmodels Logit example uses scikit-learn's bundled breast cancer data.
Auto MPG and Bike Sharing download UCI archives on the first run and verify
SHA-256 checksums before caching them under `.cache/uci/`.

The scikit-learn Titanic, Adult, and Ames Housing examples use pinned OpenML
dataset IDs and cache downloads in `.cache/openml/`. Spark notebooks download
the public source files into `.cache/spark/`, verify pinned SHA-256 checksums,
and parse them with Spark's CSV reader using explicit schemas. The first run
needs internet; later runs reuse the cache. Notebooks record source identity,
checksums, selected columns, and column types. Dataset-specific preprocessing
and missing/unseen-category policies are explained in each notebook.

Spark notebooks use Spark DataFrames for input casting, deterministic hash-based
splits, training, evaluation, and missing/unseen-category probes. OMLE scoring
runs on executors through `omle-spark`, with its bundled JARs configured before
session creation. Native and OMLE predictions are joined by unique row IDs and
compared with Spark expressions; no pandas, NumPy, or scikit-learn code is used.
Spark splits differ from the scikit-learn examples. The published Spark bridge's
numeric-null behavior is handled by preserving missing inputs as IEEE NaN before
OMLE scoring; learned imputation stays in the exported graph. These examples run
locally; cluster deployments need source and model paths accessible to executors.

Notebooks locate the repository root from the working directory and write to
`models/<task>/<dataset>/`. New recipes use `<recipe>-environment.json` so their
run records do not overwrite each other. Git ignores the environment reports.
The repository includes small reviewed OMLE files for the viewer links.
Native framework model files are optional.

Seeds and exact package versions are recorded by the example. This initial
requirements file is not a lockfile; dependency versions can be pinned after
reviewing the first example in the intended environment.

## Verification

Each notebook reports held-out quality metrics separately from OMLE verification.
Classification checks labels and probabilities, regression checks numeric
predictions and clustering checks cluster IDs. The statsmodels Logit notebook
derives labels from the predicted probability of malignancy. Auto MPG also checks
the standard error and both pairs of interval bounds against statsmodels.

Each notebook inspects operators and validates the saved graph before opening
the viewer. Run the cells locally to see results and interact with the graph.
Notebook outputs are cleared for Git.

The random-forest recipes use float32 feature inputs to match scikit-learn tree
inference at split thresholds. Other recipes document their own preprocessing.
Do not compare independently trained frameworks for identical predictions.
