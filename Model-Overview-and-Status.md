This page contains an overview of models models available _and_ missing in Statsmodels.  Models have been categorized into 5 groups:
* **Ready** - The code has been tested, results are correct and the most useful features have been implemented.  This does not necesarily imply that there are no `TODO` items or that it has all of the features of an alternative statistical software package.
* **Incomplete** - The code has been tested, results are correct but there are non-trivial missing features, for example standard errors.
* **WIP** - Work in progress, possibly in the _sandbox_ or possibly in an unmerged branch.  Models in this category should link to relevant information about the status of the code.
* **Not started** - There is no evidence that this model has been started, and so it is a good candidate for a contribution.
* **??** - Current status unknown

1. Cross-Section
    * OLS, GLS, WLS - **Ready**
    * Feasible GLS, GLSAR, GLSHet - **Incomplete**
    * 2SLS, IV GMM, LIML - **Ready** **Incomplete**
    * Quantile Regression - **Ready**
    * Generalized Linear Models (GLM) - **Ready**
    * Robust Limear Models - **Ready**
    * Limited Dependent Variable Models
        * Problt, Logit - **Ready**
        * Multinomial Regression - **Ready**
2. Time Series
    * ARMA, ARIMA - **Ready**
    * Seasonal ARIMA - **Not Started**
    * Unit Root Testing 
        * Augmented Dickey Fuller - **Ready**
        * Phillips Perron - **Not started**
        * DF GLS  - **Not started**
    * VAR
        * Granger Causality Testing  - **Ready**
        * Impulse Responses  - **Ready**
        * factor models - **Not started**
        * Factor Augmented VAR  - **Not started**
    * Cointegration Testing
        * Engle granger - ??
        * DOLS, FM-OLS - **Not started**
        * Joint Estimation of VECM - **WIP** ??
    * Univariate ARCH Models - **Not started**
    * Multivariate ARCH Models - **Not started**
3. Panel - **WIP**
    * Generalized Estimating Equations (GEE) - **Ready**
    * Mixed effects models - **WIP** 
    * dynamic panel data (LIML or system GMM)  - **Missing** 
4. Systems of Equations
    * SUR, Simultaneous Equations, 3SLS - **WIP**
5. Microeconometrics (Other)
    * Nonparametric Estimation (Micro-type)
        * Kernel regression - **Incomplete**
        * Partial linear models - **Incomplete**
        * Generalized additive models - **Incomplete** ??
    * Propensity score matching  - **??** 
    * Regression discontinuity - **Not started**
5. Scaffolding - _These are not exactly models.  Scaffolding contains more general components that can be used to create other models.  For example, Non-linear Least Squares (NLLS), would be useful in creating a Box-Cox regression model._
    * NLLS - **WIP** 
    * GMM - **WIP**
    * Bootstrapping 