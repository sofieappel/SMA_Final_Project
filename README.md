# Reproduction and extension of the results from *Slime mould algorithm: A new method for stochastic optimization*

by Sofie Appel

## Abstract

The Slime Mould Algorithm (SMA) is a stochastic, population-based optimization algorithm inspired by the foraging behavior of *Physarum polycephalum*. This project reproduces the convergence curve results from the original 2020 SMA paper using the Python mealpy library and investigates whether SMA can be adapted to improve feature selection for machine learning. SMA and a developed version of the algorithm are compared against genetic algorithm and random search approaches using the Madelon dataset. Although genetic algorithm achieved the highest test accuracy (0.8489), both SMA implementations substantially improved upon the baseline SVM accuracy of 0.5833, with SMA selecting the fewest features on average.

## Demos

### SMA Convergence Curves

The following plots reproduce the convergence behavior of the Slime Mould Algorithm from the original paper.

|| | |
| :---: | :---:| :---:|
|![Sphere Convergence Curves](notebooks/img/convergence_curves.png)|![Rosenbrock Convergence Curves](notebooks/img/convergence_curve_rosenbrock.png)|![Rastrigin Convergence Curves](notebooks/img/convergence_curve_ragistrin.png)|

### Feature Selection Performance Comparison

The following plots show the distribution of test accuracy and fitness for feature selection of four algorithms. 

![distributions](results/figures/distributions.png)



## Methodology

An investigation into if SMA could improve the performance of a machine learning model, feature selection on the Madelon dataset, was performed. The Madelon dataset is a synthetic dataset designed specifically for testing algorithms of their performance on feature selection. The dataset contains 500 features, 5 of those features are informational and 15 are redundant. The remaining features are noise variables. When SVM is run on all 500 features, the test accuracy is 0.5833 (Guyon). SMA, developed SMA, random search (Random), and genetic algorithm (GA) were all applied to the dataset to compare performance. The parameters of the algorithms were kept consistent and can be seen in the table below:

|Parameter| Value|
|---|---|
|Population size| 30 |
|Epochs|  200 |
|$\lambda$| 0.01|
|Runs|  30 |

The dataset was first split into 70\%/30\% train/test. The training data was then run through a random forest feature filter that collected the 50 best performing features. Without this filter, the optimizers converged towards feature subsets containing only 1 or 2 features. 

Every iteration, the optimizer assigns a number from 0 to 1 of 50 features. The features above 0.9 were kept, then the subset is scored with a KNN classifier using 3-fold cross-validation. The fitness score assigned is the CV error plus a small penalty for more features as shown in the equation below:

$$Fitness = CV Error + \lambda\frac{N_f}{N}$$

where:

* CV Error is the average classification error from 3-fold cross-validation
* $\lambda$ is the penalty coefficient (0.01)
* $N_f$ is the number of selected features 
* N is the total number of available features (50)

Once the search is finished, SVM is trained on the best subset of features, then accuracy is scored on the held out test data. 


## Reproduce

This project was developed using Jupyter Notebooks. The required Python packages are listed in requirements.txt.

### Environment Setup

1. Clone the repository:

```
git clone https://github.com/sofieappel/SMA_Final_Project.git
cd SMA_Final_Project
```
2. Create and activate a mealpy virtual environment: 

```
conda create -n mealpy_env python=3.10 -y

conda activate mealpy_env

```
3. Install the required dependencies:

```
pip install -r requirements.txt
```
4. Register the environment as a Jupyter kernel:

```
pip install ipykernel
python -m ipykernel install --user --name mealpy_env --display-name "Python (mealpy_env)"
```

5. Launch Jupyter Notebook:

```
jupyter notebook
```

### Running the Experiments

The project contains two primary notebooks:

| Notebook| Description|
|---|---|
| reproduce_results.ipynb | Reproduces the convergence curves from the original Slime Mould Algorithm paper using the mealpy library.|
| extend_results.ipynb | Applies SMA, developed SMA, genetic algorithm, and random search to the Madelon dataset and compares their feature selection performance.|

Run each notebook from top to bottom to reproduce the corresponding experiments. 

## Key Findings

### SMA Reproduction

* Reproduced the convergence curve experiments from the original 2020 Slime Mould Algorithm paper using the Python mealpy library.

* Evaluated the algorithm's convergence behavior across multiple optimization functions to assess its ability to balance exploration and exploitation.

### Feature Selection Extension

* Improved baseline SVM test accuracy from 58.33% to 84.89% using genetic algorithm-based feature selection, an increase of 26.56 percentage points.

* SMA achieved 79.43% test accuracy, improving baseline performance by 21.10 percentage points.

* Developed SMA achieved 78.00% test accuracy, improving baseline performance by 19.67 percentage points.

* SMA selected the fewest features on average (4.57 out of 50), compared to 5.50 for developed SMA, 7.70 for genetic algorithm, and 8.67 for random search.

* Genetic algorithm achieved the lowest average fitness (0.0939) and lowest fitness standard deviation (0.0038) across 30 independent runs.

* Random search outperformed both SMA implementations in test accuracy, achieving 82.06%.


## References 
Gharehchopogh FS, Ucan A, Ibrikci T, Arasteh B, Isik G. (2023). *Slime mould algorithm: A comprehensive survey of its variants and applications*. Arch Comput Methods Eng. https://pmc.ncbi.nlm.nih.gov/articles/PMC9838547/#Sec40

Guyon, I., Gunn, S., Ben-Hur, A., Dror, G. (2004). *madelon*. OpenML. https://openml.org/search?type=data&sort=version&status=any&order=asc&exact_name=madelon&id=1485

Li, S., Chen, H., Wang, M., Heidari, A., Mirjalili, S. *Slime mould algorithm: A new method for stochastic optimization*. Future Generation Computer Systems. https://doi.org/10.1016/j.future.2020.03.055

Tero et al. (2010) *Rules for biologically inspired adaptive network design*. Science. https://www.science.org/doi/10.1126/science.1177894

Thieu. (2021). *mealpy.bio based package*. MEALPY. https://mealpy.readthedocs.io/en/latest/pages/models/mealpy.bio_based.html#module-mealpy.bio_based.SMA