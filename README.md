# Python Trees Practice – Data Structures & Libraries

This project demonstrates how to work with various tree-based data structures in Python. It covers basic binary tree implementations, Binary Search Trees (BST), general trees for organizational charts, and professional libraries like `bigtree`, `sortedcontainers`, and `scikit-learn`.

The project explores three main areas:
- **Binary Search Trees (BST)**: Recursive and iterative implementations of insertion, search, and deletion.
- **General Trees (Organization Chart)**: ID-based hierarchy management using custom classes and CSV data (`org_chart.csv`) as well as `bigtree`.
- **Professional Libraries**: Using `bigtree` for path-based trees, `sortedcontainers` for high-performance sorted collections, and `scikit-learn` for decision trees.

## 🛠️ Technologies Used
* **Python 3.12**
* **bigtree**: Path-based tree construction and visualization.
* **Pandas**: Data manipulation for tree construction.
* **SortedContainers**: High-performance sorted list and dictionary.
* **Scikit-learn**: Machine learning decision trees.
* **Anaconda/Conda**: For environment and package management.
* **Jupyter Notebook**: For interactive tree exploration.

## ⚙️ Installation & Environment Setup
This project was created using **Anaconda**. To ensure all dependencies (like `bigtree`, `pandas`, and `scikit-learn`) are correctly installed and to avoid version conflicts, please use the provided `environment.yml` file to rebuild the virtual environment.

### 1. Rebuild the Environment
Open your terminal or Anaconda Prompt and run:
```bash
conda env create -f environment.yml
```

### 2. Activate the Environment
Once the installation is complete, activate the new environment:
```bash
conda activate trees_practice
```

### (Optional) Register the Kernel for Jupyter
If you want to use this environment specifically within a global Jupyter installation, you can register it as a kernel:
```bash
python -m ipykernel install --user --name trees_practice --display-name "Python (trees_practice)"
```

### 3. Launch the Project
Explore the implementations interactively using the Jupyter Notebook:
```bash
jupyter notebook trees_practice.ipynb
```
