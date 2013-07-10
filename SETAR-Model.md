### Implementation Notes

#### Estimation: Hansen vs Tsay vs (???)

There are several approaches to estimating SETAR models, which seem to vary in their ability to estimate the hyperparameters and in their ability to calculate high order SETAR models.

Tsay's approach, which I haven't pursued, emphasizes graphical analyses to identify e.g. thresholds, whereas Hansen's approach allows them to be estimated.

On the other hand, Hansen only covers in detail 2 and 3 order models. 4th order models would work even in the current implementation, but we run into a curse of dimensionality problem: the grid space gets increasingly larger as the order increases because the number of threshold parameters to include in the grid is what is increasing.

Practically, it doesn't seem to me that there is much demand for 4th order or greater SETAR models, but perhaps that's not a good reason for waiving them away.

### Unit testing

Unfortunately the tsDyn.setar model has not yet reproduced the results I'm getting. It may be that I will need to test against another package somewhere (perhaps Hansen's code?).

### Econometrics TODO

- Implement grid search for delay and thresholds hyperparameters
- Add test statistic calculation, and bootstrapping framework
- Add model selection, SETAR(j), test (just application of doing to bootstrapping to compute the p-value of the test stat)
- Apply white's correction to the standard errors
- Add prediction/forecasting
- Consider adding the heteroskedasticity case, have to be careful about assumptions on functional form of conditional variance

### Statsmodels TODO

- See TODOs in file
- Add results class
- General cleanup (pep8, docstrings, etc.)
- What is appropriate parent class?
- How best to do the estimation? Right now I call a new OLS class, but maybe better to use the parent class' fit function instead?
- Since grid search and bootstrapping will require estimating the OLS many times from within the class, this may be a reason why using the parent class' fit function wouldn't necessarily be the right answer here?
- How to use dates, etc (or maybe it's only used for forecasting?)
- etc.

### Implementation TODO

- Is Hansen's implementation be fast enough? For how high a SETAR order? How many obs? Is my implementation of Hansen fast enough?

- Results Class : Most likely the results will be a combination of RegressionResults and ARResults. ARResults has several methods specific to the implementation in the AR model. One possibility would be to pull this out into another intermediate results class. The AR model is maximum likelihood based, while the SETAR, TAR will be least squares based. However, that mainly means that there is less in common in the Model class, large parts will still be the same in the Results class.

### Extensions TODO

#### Generalize to TAR

I don't think this should be too hard, since (I think) all it requires is that the threshold variable be specified. So SETAR could subclass TAR, and just give it the lag according to the delay.

#### Integrate with STAR

It's possible that we will want to do STAR -> TAR -> SETAR as the class hierarchy, since I _believe_ that all are in the end estimated with conditional least squares, and they just depend on the transition function and the nature of the threshold variable. This will become more clear as I work on the STAR model.

#### Find nice ways to integrate nonlinear time series into the linear time series framework

Most introductions to nonlinear time series emphasize that nonlinear models are sufficiently more complicated (and more hassle) that if you can get away with a linear specification, you should. With that in mind, it seems like it would be nice to have some kind of smooth integration between AR, SETAR, TAR, and STAR, especially since they are technically nested.

Normally I'd think of subclassing (e.g. STAR -> TAR -> SETAR -> AR), but the theory for AR is so much farther advanced that I don't think it would ever make practical sense to actually do that.

Possibly some kind of wrapper class, that centralized all the nonlinear testing functionality along with the different modeling approaches?

#### Integrate with supLR

Test statistic is actually a supLR statistic. It would be good to make the supLR test general enough to cover this case.
