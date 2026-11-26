# Machine Learning Laboratory Experiments

A collection of **13 Machine Learning laboratory experiments** implemented in Python. This repository brings together practical work in data analysis, regression, classification, clustering, image processing, deep learning, and dimensionality reduction.

**GitHub repository:** [Machine-Learning_Experiments](https://github.com/TejasVadgama/Machine-Learning_Experiments)  
**Maintainer:** [TejasVadgama](https://github.com/TejasVadgama)

## Experiments

| No. | Experiment | Main concepts |
|---:|---|---|
| 01 | Data Analysis | Data inspection, cleaning, exploratory analysis, and visualization |
| 02 | Single Variable Linear Regression | Regression with one independent variable; model fitting and prediction |
| 03 | Multiple Variable Linear Regression | Regression using multiple independent variables |
| 04 | Polynomial Regression | Polynomial feature transformation and regression |
| 05 | K-Nearest Neighbors (KNN) | Distance-based classification and choosing the number of neighbors |
| 06 | K-Means Clustering | Centroid-based clustering and selecting the number of clusters |
| 07 | Hierarchical Clustering | Agglomerative clustering, linkage, and dendrograms |
| 08 | DBSCAN Clustering | Density-based clustering, core points, and noise detection |
| 09 | Support Vector Machine (SVM) | Support-vector classification and decision boundaries |
| 10 | Decision Tree and Random Forest | Tree-based classification and ensemble learning |
| 11 | Kernel Based Image Processing | Image filtering using convolution kernels |
| 12 | Convolutional Neural Network (CNN) | Convolution, pooling, and image classification |
| 13 | Principal Component Analysis (PCA) | Feature scaling, dimensionality reduction, and explained variance |

## Repository Structure

Most experiments are kept as individual Python files in the repository root. Experiment 11 has a separate folder because it also requires an input image.

```text
Machine-Learning_Experiments/
│
├── README.md
├── requirements.txt
│
├── Data Analysis.py
├── Single Variable Linear Regression.py
├── Multiple Variable Linear Regression.py
├── Polynomial_regression.py
├── KNN.py
├── K-Means Clustering.py
├── hierarchical_clustering.py
├── dbscan.py
├── SVM.py
├── Random_Forest.py
├── CNN.py
├── PCA.py
│
└── Kernel Based Image Processing/
    ├── <image-processing Python file>.py
    └── <required input image>
```

> The tree above reflects the file names visible in the working folder when this README was prepared. If you rename a file, update its name in this tree so the documentation stays in sync with the repository.

## Technologies and Libraries

- **Python** – experiment implementation
- **NumPy and Pandas** – numerical operations and data handling
- **Matplotlib and Seaborn** – plots and data visualization
- **Scikit-learn** – regression, classification, clustering, preprocessing, and model evaluation
- **SciPy** – scientific and image-processing operations
- **OpenCV** – image loading and processing
- **TensorFlow / Keras** – convolutional neural networks
- **pydot** – Python interface used by graph-visualization code, where applicable

The packages are listed in [`requirements.txt`](requirements.txt).

## Getting Started (Windows and VS Code)

### 1. Clone the repository

Open PowerShell or the VS Code terminal and run:

```powershell
git clone https://github.com/TejasVadgama/Machine-Learning_Experiments.git
cd Machine-Learning_Experiments
```

### 2. Create a virtual environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can run the environment's Python directly with `.\.venv\Scripts\python.exe` or use the Command Prompt activation script `\.venv\Scripts\activate.bat`.

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Run an experiment

Run the relevant Python file from the repository root. For example, if the file is named `KNN.py`:

```powershell
python ".\KNN.py"
```

For another experiment, replace `KNN.py` with that experiment's actual filename. For Experiment 11, open the image-processing folder and use the Python filename stored inside it.

If you are using a Jupyter notebook (`.ipynb`), start Jupyter with:

```powershell
jupyter notebook
```

## Datasets and Input Files

Some experiments use built-in datasets or generated sample data. Others expect external files. The source versions reviewed for this repository refer to the following input names:

| Experiment | Input file expected by the reviewed source |
|---|---|
| 01 – Data Analysis | `netflix_titles.csv` |
| 02 – Single Variable Linear Regression | `train.csv` |
| 03 – Multiple Variable Linear Regression | `laptops_Dataset.csv` |
| 08 – DBSCAN Clustering | `KMeans.csv` |
| 11 – Kernel Based Image Processing | An image file, for example `cat_image.jpg` |

Make sure each required dataset or image is present at the path used in its Python file. If you use a different filename or folder, update the path in the code. Do not upload private, confidential, or personally identifying data, and only redistribute datasets when their licence permits it.

Some experiments use datasets loaded by Scikit-learn or Keras, such as Iris, Diabetes, or Fashion-MNIST. Those datasets may be downloaded by the relevant library when the code runs.

## Notes

- The repository is intended for educational and laboratory work. Review each experiment's code and outputs before using it for assessment.
- Run the scripts in a compatible Python environment. TensorFlow compatibility can depend on your installed Python version and operating system.
- Some tree-visualization workflows that use `pydot` may also require the separate **Graphviz** application to be installed and available on your system PATH.
- Do not commit API keys, Kaggle credentials, passwords, `.env` files, virtual environments, or temporary build/cache folders.
- Keep dataset paths relative to the repository where possible so the experiments can run on another computer.

## Author

**Tejas Vadgama**  
GitHub: [@TejasVadgama](https://github.com/TejasVadgama)
