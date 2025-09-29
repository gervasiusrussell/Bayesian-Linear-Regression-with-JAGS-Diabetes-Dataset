# Bayesian Linear Regression with JAGS – Diabetes Dataset

This project applies **Bayesian Linear Regression** using **JAGS** (`rjags` in R) to model **Glucose levels** as a function of multiple health predictors from the **Pima Indians Diabetes dataset**.

The workflow includes data preprocessing, Bayesian model specification, MCMC sampling, diagnostics, model evaluation (WAIC & DIC), and **Posterior Predictive Checks (PPC)**.

---

## 📂 Dataset

* Source: [Pima Indians Diabetes Dataset](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
* Variables used (excluding `Outcome`):

  * Pregnancies
  * Glucose (response variable, scaled)
  * BloodPressure
  * SkinThickness
  * Insulin
  * BMI
  * DiabetesPedigreeFunction
  * Age

---

## ⚙️ Methodology

1. **Data Preprocessing**

   * Removed `Outcome` column.
   * Scaled predictors and response.
   * Checked for missing values.

2. **Bayesian Model in JAGS**

   [
   Y_i \sim \mathcal{N}(\alpha + X_i \cdot \beta, \tau^{-1})
   ]

   * Priors:

     * (\beta_j \sim \mathcal{N}(0, 0.001))
     * (\alpha \sim \mathcal{N}(0, 0.001))
     * (\tau \sim \text{Gamma}(0.1, 0.1))

3. **MCMC Sampling**

   * 2 chains
   * 1000 adaptation + 1000 burn-in iterations
   * 1000 posterior draws per chain

4. **Model Diagnostics**

   * Trace plots
   * Geweke Diagnostic
   * Gelman-Rubin (R-hat)
   * Effective Sample Size (ESS)

5. **Model Evaluation**

   * Deviance Information Criterion (**DIC**)
   * Watanabe-Akaike Information Criterion (**WAIC**)

6. **Posterior Predictive Checks (PPC)**

   * Implemented general PPC function for:

     * Linear regression
     * Logistic regression
     * Poisson regression
     * Beta regression
   * Computed Bayesian p-values and visualized fit.

---

## 📊 Key Results

* The Bayesian linear regression converged well (R-hat ≈ 1.0, stable trace plots).
* Posterior predictive checks indicate the model adequately explains variance in glucose.
* WAIC and DIC were computed for model comparison.
* Flexible PPC function enables extending this framework to other regression families.

---

## 🛠️ Tech Stack

* **R**

  * `rjags` (Bayesian inference with JAGS)
  * `coda` (MCMC diagnostics, WAIC/DIC)
  * `tidyverse` (data manipulation, visualization)

---

## ▶️ How to Run

1. Clone this repository.
2. Download the dataset (`diabetes.csv`) into the working directory.
3. Open the `.Rmd` file in **RStudio**.
4. Knit to HTML or run chunks interactively.

---

## 📈 Example Output

* **Trace plots** showing good mixing of chains.
* **Histograms** of posterior predictive distributions.
* **Posterior Predictive p-values** for model adequacy.

---

## ✍️ Author

Prepared by **Gervasius Russell**
🎓 Data Science Student – BINUS University
