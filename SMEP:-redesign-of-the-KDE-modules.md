# SMEP: redesign of the KDE modules

__Status:__ Design

## Purpose

The current design of the KDE is not flexible enough to allow for inserting various algorithms, for instance to allow for boundary correction.

The purpose of this document is to provide a structure for the KDE module to allow for custom algorithms and easier experimentation later on. It should also allow the integration of the algorithms currently implemented in the ``kde`` module available on PyPI in the ``pyqt_fit`` package.

The design should also allow for efficient implementation and should keep the current principles shared among the various fitting methods offered by ``statsmodels``. In particular, it seems that ``statsmodels`` as a multi-process job mechanism, and it should be possible to use it.

__To Discuss:__ In the current version of ``statsmodels`` the parametrization of algorithms using strings and dispatch tables is fairly ubiquitous. I would suggest to use a more pythonic approach and simply use objects with well defined API for all parts. To my mind, this has three advantages:

1. this will force us to define and publish the interface, which is good for documentation
2. this will make it easy for users to provide their own version of the algorithms if they want to
3. IDE/shells can use objects more readily than strings for completion or for presenting help

## Main usage of the module

As I see it, a simple session should look like this:

    >>> import numpy as np
    >>> from statsmodels.api.nonparametric import kde
    >>> X = np.exp(np.randn(1e6))  # Log-normal distribution
    >>> model = kde.KDE(X)
    >>> est = model.fit()
    >>> xs = np.r_[0:10:1024j]
    >>> ys = est(xs) # Estimate the KDE on a defined set of points
    >>> YS = est.cdf(xs) # Estimate the cumulative distribution function
    >>> xs, ys = est.grid(2**20)  # Estimate the KDE on a grid so as to be as efficient as possible

If we want to specify some particular estimation method, for example assuming we have an object ``log_transformed`` that would estimated the distribution in log-space:

    >>> model.lower = 0  # Set the lower bound to 0 (otherwise the log doesn't make sense)
    >>> model.method = log_transformed
    >>> est = model.fit()
    >>> xs, ys = est.grid(2**20)  # The grid is likely to be non-uniform

Fitted parameters can then be accessed as attributes:

    >>> print("Bandwidth = ", est.bandwidth)
    >>> print("method = ", est.method) # Method really used, may be different than the one selected!

## Functions that are needed

Of course, we should at least offer the same functions as are available right now. This include:

  - selection of the bandwidth algorithm
  - selection of the kernel used
  - estimation of the CDF, cumulative hazard function, entropy, inverse CDF and survival function
  - allow weighting of the dataset
  - point evaluation (i.e. on points defined by the user)
  - adjustment of the bandwidth

I would like to add what is handled by ``pyqt_fit``, namely:

  - local adjustment of the bandwidth (i.e. each point may have a different bandwidth)
  - choice of the grid size for efficient evaluation at evaluation time
  - definition of the boundaries of the domain
  - select the method used to evaluate the PDF

Of course, we should strive to get as efficient an implementation as possible. This is why I would like to have the ``fit`` method returned a new object, so we have the option to switch method based on data properties. That would allow for a single ``KDE`` class that would selected univariate algorithms when appropriate.

## Design of the modules

__Note:__ I understand that the design I am suggested is heavily influenced by the one of ``pyqt_fit``. If you disagree with it, don't hesitate to discuss about it.

The main ``KDE`` class is responsible for gathering all the data needed to perform the fitting. This means:
  - The kernel to use
  - The bandwidth estimation method or value
  - Definition of the domain supporting the density (e.g. lower and upper bounds)
  - The density estimation method

Fitting the ``KDE`` object will provide a ``FittedKDE`` object that will forward the calls to the estimation method in order to provide a unified interface to the user and to the method. This means that users will be able to use flexible notations (i.e. single numbers, lists, numpy array, ...) but the method will be guaranteed to receive valid, indexable ``ndarray`` for everything.

### Kernel definition

The kernels should provide simple kernels, of fixed variance and mean. I think we shouldn't be shy to add methods to the kernels as long as we can provide default numerical estimations based on the density itself. For example, in ``pyqt_fit``, the univariate kernels are only required to provide the PDF of the kernel, but may also provide:

  - the upper and lower bound for the kernel
  - an efficient cutting value for this kernel, i.e. a value ``c`` such that ``cdf(c) - cdf(-c) ~ 1``
  - the cumulative distribution function
  - the first partial moment
  - the second partial moment
  - the FFT of the kernel
  - the DCT of the kernel

But by inheriting the ``Kernel1D`` class, all of these methods but the bounds and cutting values are estimated from the PDF.

__Note:__ In other places in the ``statsmodels``, kernels also have their order set.

### Bandwidth estimation



### Density estimation method

## Caveat

## Existing code

