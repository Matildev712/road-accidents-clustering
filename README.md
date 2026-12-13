# Road Accident Segmentation with Unsupervised Learning

Exploring a car insurance claims dataset to find groups of similar road accidents and flag unusual claims that may deserve a closer look.

> Unsupervised Learning Methods · BSc in Data Science, ISCTE · 2025/26 · Group project (Beatriz Teixeira, Inês Reis, Leonor Neves and Matilde Valadas)
>
> **My contribution:** wrote most of the code: data preparation, outlier detection, PCA and clustering.

## Data
909 accidents and 24 variables describing the incident (type, collision, severity, time, vehicles, injuries, witnesses, police report), the claim amounts (total, injury, property, vehicle), the insurance policy and policy holder, and the vehicle. A description of the variables is in [`docs/descricao_variaveis.pdf`](docs/descricao_variaveis.pdf).

## Methods
1. **Preparation:** missing values ("?") kept as an explicit category, split into input and profile variables, one-hot encoding.
2. **Outlier detection:** Isolation Forest.
3. **Dimensionality reduction:** Principal Component Analysis (PCA).
4. **Clustering:** k-means, k-medoids (PAM), hierarchical clustering and Gaussian mixture models (mclust), compared with silhouette scores.
5. **Profiling:** clusters described with the profile variables (age, tenure, claim amounts, education, occupation, car make).

## Key results
- Isolation Forest flagged **28 potentially anomalous claims**, a useful screening step for possible fraud (not proof of fraud on its own).
- PCA reduced redundancy and collinearity before clustering.
- **k-means (6 clusters)** was chosen for interpretation, separating lower-risk groups from groups with more frequent or more severe claims.

## Repository structure
```
analysis.R                 full analysis
docs/descricao_variaveis.pdf  variable descriptions
report/relatorio.pdf       final report (Portuguese)
```

## Tech stack
R · isotree · cluster · factoextra · mclust · psych · ggplot2
