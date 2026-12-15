# Temporal disaggregation and Benchmarking methods based on 'JDemetra+' 3.x

Abstract

The `rjd3bench` package provides a variety of methods for temporal
disaggregation and interpolation, benchmarking, reconciliation and
multivariate temporal disaggregation, and calendarization. It is part of
the interface to the ‘JDemetra+’ 3.x time series analysis software and
incorporates statistical methods described in the latest European
Statistical System (ESS) guidelines on temporal disaggregation,
benchmarking, and reconciliation. The package relies on highly efficient
algorithms. Most are based on an equivalent state‑space representation
of the underlying model or mathematical problem, with computational
efficiency further enhanced by replacing matrix operations with
functional forms.

## Introduction

The methods implemented in the package `rjd3bench` intend to bridge the
gap when there is a lack of high frequency time series or when there are
temporal (and contemporaneous) inconsistencies between the high
frequency series and the corresponding low frequency series. Although
this can be an issue in any fields of research dealing with time series,
methods of temporal disaggregation and interpolation, benchmarking,
reconciliation and multivariate temporal disaggregation, and
calendarization are extensively used in the production of official
statistics. For example, National Accounts are usually compiled
according to different frequencies of production: annual series, the low
frequency data, based on precise and detailed sources and quarterly or
monthly series, the high frequency data, which usually rely on less
accurate sources but give information on a timelier basis. In such case,
the use of temporal disaggregation and benchmarking methods can be used
to achieve consistency between annual and quarterly or monthly national
accounts over time.

The package `rjd3bench` is an interface to the highly efficient
algorithms developed in the official [‘JDemetra+’ 3.x time series
software](https://github.com/jdemetra). Most algorithms are based on an
equivalent state‑space representation of the underlying model or
mathematical problem, with computational efficiency further enhanced by
replacing matrix operations with functional forms. The package provides
a wide variety of methods, included those suggested in the *ESS
guidelines on temporal disaggregation, benchmarking and reconciliation
(Eurostat, 2018)*.

General documentation for JDemetra+ is available
[here](https://jdemetra-new-documentation.netlify.app/). Several
temporal disaggregation and benchmarking methods of this package are
also available through the graphical user interface (GUI) of JDemetra+.
Practical guidance on the use of the temporal disaggregation and
benchmarking algorithms provided in JDemetra+ can be found in the
dedicated [Benchmarking and Temporal
Disaggregation](https://jdemetra-new-documentation.netlify.app/a-benchmarking)
section of the documentation.

## Set-up & Data

The various methods are illustrated using two datasets:

- The *Retail* dataset contains monthly figures over retail activity of
  various categories of goods and services from 1992 to 2010.
- *qna_data* contains two datasets. The first dataset, ‘B1G_Y_data’,
  consists of three annual benchmark series representing Belgian value
  added in the chemical industry (CE), construction (FF) and transport
  services (HH) over the period 2009-2020. The second dataset,
  ‘TURN_Q_data’, contains the corresponding quarterly indicators, namely
  turnover indicators, covering the period 2009Q1-2021Q4.

``` r

library("rjd3bench")
Retail <- rjd3toolkit::Retail
qna_data <- rjd3bench::qna_data
```

## Temporal disaggregation and interpolation methods

Temporal disaggregation and interpolation are related to each other and
to benchmarking. They share similar properties and methods but they
differ in their purpose.

Temporal disaggregation is usually associated with flow series. The
purpose is to break down a low frequency time series into a higher
frequency time series, where the low frequency series correspond to the
sum or average of the corresponding higher frequency series.

Interpolation is typically applied to stock series and aims to estimate
missing values between the observed data points given by the
low-frequency series. For example, an annual observation may correspond
to the value recorded in the fourth quarter or twelfth month of a
higher-frequency series. The objective is then to derive estimates for
the intervening quarters or months.

For the Chow-Lin method and its variants Fernandez and Litterman,
temporal disaggregation and interpolation are implemented in separate
functions, namely
[`temporal_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation.md)
and
[`temporal_interpolation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation.md).
In contrast, for the other methods, both operations are integrated into
a single function.

Furthermore, *raw* versions of the
[`temporal_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation.md)
and
[`temporal_interpolation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation.md)
functions are available for the Chow-Lin method and its variants
Fernandez and Litterman. The functions
[`temporal_disaggregation_raw()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation_raw.md)
and
[`temporal_interpolation_raw()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation_raw.md)
allow users to work with atypical frequency data and with any frequency
ratio. Note that for benchmarking, a function
[`denton_raw()`](https://rjdverse.github.io/rjd3bench/reference/denton_raw.md)
is also provided.

### Chow-Lin, Fernandez and Litterman

Eurostat (2018) recommends the use of regression-based models for the
purpose of temporal disaggregation and interpolation. These include the
Chow-Lin method and its variants Fernandez and Litterman.

Let $`Y_T`$, $`T=1,...,m`$, and $`x_t`$, $`t=1,...,n`$, be, respectively
the observed low frequency benchmark and the high-frequency indicators
of an unknown high frequency variable $`y_t`$. Chow-Lin, Fernandez and
Litterman can be all expressed with the same equation, but with
different models for the error term:

``` math
y_t = x_t\beta+u_t
```

where

$`u_t = \rho u_{t-1} + \epsilon_t`$, with $`|\rho| < 1`$ (Chow-Lin),

$`u_t = u_{t-1} + \epsilon_t`$ (Fernandez),

$`u_t = u_{t-1} + \rho(\Delta u_{t-1}) + \epsilon_t`$, with
$`|\rho| < 1`$ (Litterman)

The high-frequency estimates must satisfy the temporal constraint. For
example, in the case of temporal disaggregation of flow variables with
additive conversion, it is:

``` math
\sum_{t \in T} y_t = Y_T
```

where $`t \in T`$ denotes all high-frequency periods belonging to the
low-frequency period T.

More generally, the temporal constraint can also be written in matrix
form as:

``` math
Y = Cy,
```

where $`C = I_m \otimes c`$, $`c`$ is a row vector of size $`s`$ which
is the frequency ratio between the disaggregated or interpolated series
and the low frequency benchmark. The distinction between temporal
disaggregation and interpolation lies in the definition of this vector
c:

- Temporal disaggregation: $`c = [1,1,...,1]`$ for aggregation (e.g.,
  flow variables) and $`c = [1/s,1/s,...,1/s]`$ for average conversion
  (e.g., indexes).
- Interpolation: $`c = [0,0,...,1]`$ when the low-frequency observations
  corresponds to the last value of the interpolated series,
  $`c = [1,0,...,0]`$ when it corresponds to the first value, and
  similarly for other positions (e.g., stock variables).

In this package, the Chow-Lin, Fernandez and Litterman methods are
estimated using an equivalent state-space representation of the
underlying model. While mathematically equivalent to the classical
matrix formulation, some differences arise in the parametrization of the
model.

In particular, for the Fernandez and Litterman methods, a diffuse
initialization of the states is used by default. As a result, a constant
is implicitly included and absorbed into the initial state vector, and
therefore does not appear explicitly in the output. The resulting
high-frequency estimates are identical to those obtained from the
classical formulation with a constant term, but the latter is
effectively hidden. To recover the usual parametrization and obtain an
explicit estimate of the constant, set `zeroinitialization = TRUE`
together with `constant = TRUE` when calling the function.

The Chow-Lin, Fernandez and Litterman methods can be estimated using the
functions
[`temporal_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation.md)
and
[`temporal_interpolation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation.md).
These functions take `ts` objects as input and support standard
frequency conversions only (i.e., annual-to-quarterly,
annual-to-monthly, and quarterly-to-monthly). Alternatively, the
functions
[`temporal_disaggregation_raw()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation_raw.md)
and
[`temporal_interpolation_raw()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation_raw.md)
require numeric vectors as input and extend the previous functions in a
way that they can deal with atypical frequency series and with any
frequency ratio.

The output of the functions
[`temporal_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation.md),
[`temporal_interpolation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation.md),
[`temporal_disaggregation_raw()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation_raw.md)
and
[`temporal_interpolation_raw()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation_raw.md)
contains the most important information about the regression including
the estimates of model coefficients and their covariance matrix, the
decomposition of the disaggregated or interpolated series, and
information about the residuals. Standard
[`print()`](https://rdrr.io/r/base/print.html) and
[`summary()`](https://rdrr.io/r/base/summary.html) methods can be
applied to the resulting object. In addition, a
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) method is
available for outputs produced by
[`temporal_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_disaggregation.md)
and
[`temporal_interpolation()`](https://rjdverse.github.io/rjd3bench/reference/temporal_interpolation.md).
It shows a decomposition of the estimated high-frequency series into its
regression and smoothing components.

``` r

# Example 1: Temporal disaggregation of annual value added in the construction sector using the
# Chow-Lin method and a quarterly indicator
Y <- ts(qna_data$B1G_Y_data[, "B1G_FF"], frequency = 1, start = c(2009, 1))
x <- ts(qna_data$TURN_Q_data[, "TURN_INDEX_FF"], frequency = 4, start = c(2009, 1))
td <- rjd3bench::temporal_disaggregation(Y, indicators = x)
y <- td$estimation$disagg # the disaggregated series
print(td)
#> Model: Ar1 
#>             coef         se         t
#> const 2078.60371 234.756347  8.854302
#> var-1   24.25466   1.994171 12.162783
#> 
#> Use summary() for more details. 
#> Use plot() to see the decomposition of the disaggregated series.

# Example 2: Interpolation using the Fernandez method without indicators, when the low-frequency
# observations corresponds to the last value of the interpolated series (which is the default)
Y <- rjd3toolkit::aggregate(rjd3toolkit::Retail$RetailSalesTotal, 1)
ti <- temporal_interpolation(Y, indicators = NULL, model = "Rw", freq = 4, nfcsts = 2)
y <- ti$estimation$interp # the interpolated series

# Example 3: Temporal disaggregation of atypical-frequency data using the Fernandez method
# with a one-period offset
Y <- c(500, 510, 525, 520)
x <- c(97,
       98, 98.5, 99.5, 104, 99,
       100, 100.5, 101, 105.5, 103,
       104.5, 103.5, 104.5, 109, 104,
       107, 103, 108, 113, 110)
td_raw <- temporal_disaggregation_raw(Y, indicators = x, startoffset = 1,  model = "Rw", freqratio = 5)
y <- td_raw$estimation$disagg # the disaggregated series

# Example 4: Interpolation of atypical frequency data using the Fernandez method without offset,
# when the low-frequency observations corresponds to the first value of the interpolated series
Y <- c(500, 510, 525, 520)
x <- c(490, 492.5, 497.5, 520, 495,
       500, 502.5, 505, 527.5, 515,
       522.5, 517.5, 522.5, 545, 520,
       535, 515, 540, 565, 550,
       560)
ti_raw <- temporal_interpolation_raw(Y, indicators = x,  model = "Rw", freqratio = 5, obsposition = 1)
y <- ti_raw$estimation$interp
```

### Model-based Denton

Denton method variants are generally expressed in mathematical terms as
a constrained minimization problem. For example, the widely used Denton
proportional first difference (PFD) method is usually expressed as
follows:

``` math
min_{y_t}\sum^n_{t=2}\left[\frac{y_t}{x_t}-\frac{y_{t-1}}{x_{t-1}}\right]^2
```

subject to the temporal constraint (flow variables, additive conversion)
``` math
\sum_{t \in T} y_t = Y_T
```

where $`y_t`$ is the value of the estimate of the high frequency series
at period t, $`x_t`$ is the value of the high frequency indicator at
period t and $`Y_T`$ is the value of the low frequency series (i.e. the
benchmark series) at period T.

But, equivalently, the Denton PFD method can also be expressed as a
statistical model considering the following state space representation:

``` math
\begin{align}
y_t &= \beta_t x_t \\
\beta_{t+1} &= \beta_t + \varepsilon_t \qquad \varepsilon_t \sim \mathrm{NID}(0, \sigma^2_{\varepsilon})
\end{align}
```

where the temporal constraint is handled by considering the cumulated
series $`y^c_t`$ rather than the original series $`y_t`$. As a result,
the last high-frequency observation within each low-frequency period
(e.g. the last quarter of the year) is observed and matches the
benchmark value. The remaining high-frequency observations are treated
as missing and estimated by maximum likelihood.

This alternative representation of the Denton PFD method provides
greater flexibility. Outliers, in particular level shifts in the
benchmark-to-indicator (BI) ratio, can be explicitly accommodated,
thereby preventing the emergence of undesirable wave effects. This is
achieved by temporarily increasing the innovation variance
$`\sigma^2_{\varepsilon}`$. In addition, high-frequency BI ratios can be
fixed over selected periods, allowing the disaggregated series to be
frozen over specific intervals or prior to a given date. By preserving
the movements of the indicator series while providing such extensions,
the model-based Denton PFD method constitutes a compelling alternative
for temporal disaggregation, interpolation, and benchmarking. A
presentation of the approach, including comparisons with
regression-based methods, is available
[here](https://www.youtube.com/watch?v=PC0tj2jMcuU).

The model-based Denton method can be applied using the
[`denton_modelbased()`](https://rjdverse.github.io/rjd3bench/reference/denton_modelbased.md)
function. Its output includes the disaggregated or interpolated series
and the BI ratios, together with their respective standard errors,
allowing confidence intervals to be constructed. Standard
[`print()`](https://rdrr.io/r/base/print.html),
[`summary()`](https://rdrr.io/r/base/summary.html) and
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) methods can be
applied to the resulting object. The
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) method displays
the disaggregated series and the BI ratios along with their
corresponding 95% confidence intervals.

``` r

# Example: Use of model-based Denton for temporal disaggregation
Y <- ts(qna_data$B1G_Y_data[, "B1G_FF"], frequency = 1, start = c(2009, 1))
x <- ts(qna_data$TURN_Q_data[, "TURN_INDEX_FF"], frequency = 4, start = c(2009, 1))
td_mbd <- denton_modelbased(Y, x, outliers = list("2020-01-01" = 100, "2020-04-01" = 100))

y_mbd <- td_mbd$estimation$disagg # the disaggregated series
print(td_mbd)
#> Available output:
#> [1] "disagg"   "edisagg"  "biratio"  "ebiratio"
#> 
#> Use summary() for more details.
#>  Use plot() to see the disaggregated series and BI ratio with their respective confidence interval.
```

### Autoregressive Distributed Lag (ADL) Models

Based on Proietti (2005), we consider a first order Autoregressive
Distributed Lag model, or ADL(1,1), which takes the form:

``` math
y_t = \phi y_{t-1} + m + gt + x_t'\beta_0 + x_{t-1}'\beta_1 + \varepsilon_t
\qquad 
\varepsilon_t \sim \mathrm{NID}(0,\sigma^2) 
\qquad 
(1)
```

subject to the temporal constraint (flow variables, additive conversion)

``` math
\sum_{t \in T} y_t = Y_T
```

where $`y_t`$ is the value of the estimate of the high frequency series
at period t, $`x_t`$ is the value of the high frequency indicator at
period t and $`Y_T`$ is the value of the low frequency series (i.e. the
benchmark series) at period T.

The ADL model nests the Chow-Lin model and its variants Fernandez and
Litterman (for Litterman, the ADL model must be formulated in the first
differences of the dependent and explanatory variables).

Recall the Chow-Lin model

``` math
\begin{align}
y_t &= x_t\beta + u_t \\
u_t &= \rho u_{t-1} + \varepsilon_t
\end{align}
```

Combine it into a single equation and substitute for $`u_{t-1}`$

``` math
y_t = x_t\beta + \rho (y_{t-1} - x_{t-1}\beta) + \varepsilon_t
```

So, the ADL model corresponds to the Chow-Lin model if

``` math
\beta_1 = -\phi\beta_0 \qquad (2)
```

and to the Fernandez model if we further assume that $`\phi = 1`$.

In this package, the ADL model is estimated based on a state space
representation of the underlying model, which is mathematically
equivalent to the classical matrix formulation.

The Chow-Lin model relies on the assumption of that the disaggragated
series $`y_t`$ and the indicator(s) $`x_t`$ are fully co-integrated (if
not stationary). The main benefit of the ADL model over Chow-Lin is that
it offers an extended modelling framework which accounts for the
uncertainty about the existence of co-integration between $`y_t`$ and
$`x_t`$. Hence, by nesting both the Chow-Lin and the Fernandez model, it
prevents potential spurious regressions between $`y_t`$ and $`x_t`$.

Moreover, as explained in Proietti (2005, section 6.2), the ADL model
can be an interesting option when the indicator is affected by a
measurement error, since it can be showed that the model assumes that
$`y_t`$ is explained by a *filtered* version of $`x_t`$, where the
weights associated to $`x_t`$ decline geometrically over time. Hence, in
such case, the indicator’s excessive volatility won’t be reflected in
the disaggregated series as it is with Chow-Lin; rather, it will be
smoothed.

The ADL disaggregation method can be called with the
[`adl_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/adl_disaggregation.md)
function. The `xar` parameter allows you to set constraints on the
coefficients of the lagged regression variables. As an alternative to
the default value “FREE” (no constraint), setting the parameter to
“SAME” corresponds to imposing the constraint (2). Such constraints, and
therefore also the relevance of switching from an ADL model to a simpler
Chow-Lin or Fernandez model, can be assessed by computing the Likelihood
Ratio (LR) statistic (cfr. example below). Finally, setting the value of
the parameter to “NONE” means that an ADL(1,0) model is considered (no
lag on $`x_t`$), which corresponds to the method suggested by Santos
Silva and Cardoso (2001).

The output of the function
[`adl_disaggregation()`](https://rjdverse.github.io/rjd3bench/reference/adl_disaggregation.md)
contains the most important information about the regression including
the estimates of model coefficients and their covariance matrix, the
disaggregated series, and information about the residuals. Standard
[`print()`](https://rdrr.io/r/base/print.html),
[`summary()`](https://rdrr.io/r/base/summary.html) and
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) methods can be
applied to the resulting object.

``` r

# Example: Use of ADL models for temporal disaggregation

Y <- ts(qna_data$B1G_Y_data[, "B1G_FF"], frequency = 1, start = c(2009, 1))
x <- ts(qna_data$TURN_Q_data[, "TURN_INDEX_FF"], frequency = 4, start = c(2009, 1))

## 1. without constraints

td_adl <- adl_disaggregation(Y, indicators = x, xar = "FREE")
y <- td_adl$estimation$disagg # the disaggregated series
print(td_adl)
#> Model: FREE 
#>        coef        se         t
#> 1 591.96748 58.844898 10.059793
#> 2  38.85308  6.334725  6.133349
#> 3 -31.75200  6.194977 -5.125442
#> 
#> Use summary() for more details. 
#> Use plot() to see the decomposition of the disaggregated series.

## 2. with constraints

### b1 = -phi * b0 (~ Chow-Lin)
td_adl_constr_1 <- adl_disaggregation(Y, indicators = x, xar = "SAME")

### phi = 1 and b1 = -b0 (~ Fernandez)
td_adl_constr_2 <- adl_disaggregation(Y, constant = FALSE, indicators = x, xar = "SAME", phi = 1, phi.fixed = TRUE)

### b1 = 0 (~ Santos Silva-Cardoso)
td_adl_constr_3 <- adl_disaggregation(Y, indicators = x, xar = "NONE")

## LR test for assessing constraint(s)
LR_stat <- -2 * (td_adl_constr_1$likelihood$ll - td_adl$likelihood$ll) # -> H0 not rejected. Chow-Lin specification is supported here.
```

### Reverse regression

Bournay and Laroque (1979) proposed an alternative regression-based
approach for temporal disaggregation. Unlike previous models, where the
target series (the disaggregated or interpolated series) was defined as
the dependent variable, this approach flips the regression and treats
the high-frequency indicator as the dependent variable and the target
series as the independent variable.

Let $`Y_T`$, $`T=1,...,m`$, and $`x_t`$, $`t=1,...,n`$, be, respectively
the observed low frequency benchmark and a single high-frequency
indicator of the unknown high frequency target variable $`y_t`$. The
model is defined as:

``` math
\begin{align}
x_t &= a + by_t + u_t \\
u_t &= \rho u_{t-1} + \varepsilon_t
\end{align}
```

subject to the temporal constraint (flow variables, additive conversion)

``` math
\sum_{t \in T} y_t = Y_T
```

The choice of which variable is dependent and which is independent is
far from arbitrary. It changes the assumptions and the interpretation of
the model, and the outcome may be very different too. In particular, if
the fit between the benchmark and the indicator is globally poor, the
smoothing part of the Chow-Lin model usually becomes more influential
(if constant \> 0), resulting in a disaggregated series that is
smoother, meaning that the indicator’s movements are dampened.
Conversely, under the reverse model above, we can have a high estimate
for parameter $`a`$ and a low estimate for $`b`$, which may result in a
disaggregated series being more volatile, effectively amplifying the
indicator’s movements.

The reverse regression method can be called with the
[`temporaldisaggregationI()`](https://rjdverse.github.io/rjd3bench/reference/temporaldisaggregationI.md)
function. The output of the function
[`temporaldisaggregationI()`](https://rjdverse.github.io/rjd3bench/reference/temporaldisaggregationI.md)
contains the disaggregated series as well as the estimates of the model
coefficients. Standard [`print()`](https://rdrr.io/r/base/print.html),
[`summary()`](https://rdrr.io/r/base/summary.html) and
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) methods can be
applied to the resulting object.

``` r

Y <- ts(qna_data$B1G_Y_data[, "B1G_FF"], frequency = 1, start = c(2009, 1))
x <- ts(qna_data$TURN_Q_data[, "TURN_INDEX_FF"], frequency = 4, start = c(2009, 1))
td_rv <- temporaldisaggregationI(Y, indicator = x)

y_rv <- td_rv$estimation$disagg # the disaggregated series
print(td_rv)
#>       coef
#> a -72.0977
#> b   0.0385
#> 
#> Use summary() for more details. 
#> Use plot() to visualize the disaggregated series.
```

``` r

# Comparison with Chow-Lin
td_cl <- temporal_disaggregation(Y, indicators = x)
y_cl <- td_cl$estimation$disagg
stats::ts.plot(y_rv, y_cl, gpars=list(col=c("red", "blue"), xaxt="n", main="Reverse regression vs Chow-Lin"))
legend("topleft",c("Reverse regression", "Chow-Lin"), lty = c(1,1), col=c("red", "blue"))
```

## Benchmarking methods

The benchmarking problem arises when time series data for the same
target variable are measured at two different frequencies with different
levels of accuracy. Typically, the high frequency series is less
reliable than the low frequency series, referred to as the benchmark.
Thus, benchmarking is the process of adjusting the high frequency series
to make it consistent with the more reliable low frequency series.

As for the temporal disaggregation and interpolation method Chow-Lin and
its variants, a *raw* version of the
[`denton()`](https://rjdverse.github.io/rjd3bench/reference/denton.md)
benchmarking method is available. The function
[`denton_raw()`](https://rjdverse.github.io/rjd3bench/reference/denton_raw.md)
allows users to deal with atypical frequency data and with any frequency
ratio.

### Denton

Denton methods relies on the principle of movement preservation. There
exist several variants corresponding to different definitions of
movement preservation: additive first difference (AFD), proportional
first difference (PFD), additive second difference (ASD), proportional
second difference (PSD).

The most widely used is the Denton PFD variant. Let $`Y_T`$,
$`T=1,...,m`$, and $`x_t`$, $`t=1,...,n`$, be, respectively the temporal
benchmarks and the high-frequency preliminary values of an unknown
target variable $`y_t`$. The objective function of the Denton PFD method
is as follows (considering the small modification suggested by Cholette
to deal with the starting conditions of the problem):

``` math
min_{y_t}\sum^n_{t=2}\left[\frac{y_t}{x_t}-\frac{y_{t-1}}{x_{t-1}}\right]^2
```

This objective function is minimized subject to the temporal aggregation
constraints $`\sum_{t \in T} y_t = Y_T`$, $`T=1,...,m`$ (flows
variables). In other words, the benchmarked series is estimated in such
a way that the benchmark-to-indicator (BI) ratio $`\frac{y_t}{x_t}`$
remains as smooth as possible, which is often of key interest in
benchmarking.

In the literature (see for example Di Fonzo and Marini, 2011), Denton
PFD is generally considered as a good approximation of the [GRP
method](#grp), meaning that it preserves the period-to-period growth
rates of the preliminary series. It is also argued that in many
applications, Denton PFD is more appropriate than GRP method as it deals
with a linear problem which is computationally easier, and does not
suffer from the issues related to time irreversibility and singular
objective function when $`y_t`$ approaches 0 (see Daalmans et al, 2018).

Denton methods can be called with the
[`denton()`](https://rjdverse.github.io/rjd3bench/reference/denton.md)
function which can deal with usual frequency conversion (i.e. annual to
quarterly, annual to monthly or quarterly to monthly). Alternatively,
the
[`denton_raw()`](https://rjdverse.github.io/rjd3bench/reference/denton_raw.md)
function requires a numeric vector as input series, but extends the
[`denton()`](https://rjdverse.github.io/rjd3bench/reference/denton.md)
function in a way that it can deal with atypical frequency series and
with any frequency ratio. The
[`denton()`](https://rjdverse.github.io/rjd3bench/reference/denton.md)
and
[`denton_raw()`](https://rjdverse.github.io/rjd3bench/reference/denton_raw.md)
functions return the high frequency series benchmarked with the Denton
method.

``` r

# Example 1: use of Denton method for benchmarking
Y <- ts(qna_data$B1G_Y_data[, "B1G_HH"], frequency = 1, start = c(2009, 1))

y_den0 <- denton(t = Y, nfreq = 4) # denton PFD without high frequency series

x <- y_den0 + rnorm(n = length(y_den0), mean = 0, sd = 10)
y_den1 <- denton(s = x, t = Y) # denton PFD (= the default)
y_den2 <- denton(s = x, t = Y, d = 2, mul = FALSE) # denton ASD

# Example 2: use of of Denton method for benchmarking atypical frequency data
Y <- c(500, 510, 525, 520)
x <- c(97, 98, 98.5, 99.5, 104,
       99, 100, 100.5, 101, 105.5,
       103, 104.5, 103.5, 104.5, 109,
       104, 107, 103, 108, 113,
       110)

y_denraw <- denton_raw(x, Y, freqratio = 5) # for example, x and Y could be annual and quiquennal series respectively
```

### Growth rate preservation (GRP)

GRP explicitly preserves the period-to-period growth rates of the
preliminary series.

Let $`Y_T`$, $`T=1,...,m`$, and $`x_t`$, $`t=1,...,n`$, be, respectively
the temporal benchmarks and the high-frequency preliminary values of an
unknown target variable $`y_t`$. Cauley and Trager(1981) consider the
following objective function:

``` math
f(x) = \sum_{t=2}^{n}\left(\frac{y_t}{y_{t-1}} - \frac{x_t}{x_{t-1}}\right)^2
```

and look for values $`y_t^*`$, $`t=1,...,n`$, which minimize it subject
to the temporal aggregation constraints $`\sum_{t \in T} y_t = Y_T`$,
$`T=1,...,m`$ (flows variables). In other words, the benchmarked series
is estimated in such a way that its temporal dynamics; as expressed by
the growth rates $`\frac{y_t^*}{y_{t-1}^*}`$, $`t=2,...,n`$, be “as
close as possible” to the temporal dynamics of the preliminary series,
where the “distance” from the preliminary growth rates
$`\frac{x_t}{x_{t-1}}`$ is given by the sum of the squared differences.
(Di Fonzo, Marini, 2011)

The objective function considered by Cauley and Trager is a natural
measure of the movement of a time series and as one would expect, it is
usually slightly better than the Denton PFD method at preserving the
movement of the series (Di Fonzo, Marini, 2011). However, unlike the
Denton PFD method which deals with a linear problem, GRP solves a more
difficult nonlinear problem. Furthermore, the GRP method suffers from a
couple of drawbacks, which are time irreversibility and potential
singularities in the objective function when $`y_{t-1}`$ approaches to
0, which could lead to undesirable results (see Daalmans et al, 2018).

The standard objective function for GRP considered by Cauley and Trager
and defined above means that we apply the benchmarking forward.
Alternatively, we could apply it backward, which means performing the
benchmarking on the reversed time series. As previsouly mentionned, this
is not equivalent when using GRP method. As altenatives, Daalmans et al
(2018) proposed two other objective functions for GRP (symmetric GRP and
logarithmic GRP) which are “time symmetric”.

Backward GRP:
``` math
f(x) = \sum_{t=2}^{n}\left(\frac{y_{t-1}}{y_t} - \frac{x_{t-1}}{x_t}\right)^2
```

Symmetric GRP:
``` math
f(x) = \frac{1}{2} \sum_{t=2}^{n}\left(\frac{y_t}{y_{t-1}} - \frac{x_t}{x_{t-1}}\right)^2 +
\frac{1}{2} \sum_{t=2}^{n}\left(\frac{y_{t-1}}{y_t} - \frac{x_{t-1}}{x_t}\right)^2
```

Logarithmic GRP:
``` math
f(x) = \sum_{t=2}^{n}\left(log\left(\frac{y_t}{y_{t-1}}\right) - log\left(\frac{x_t}{x_{t-1}}\right) \right)^2
```

The GRP method, corresponding to the method of Cauley and Trager, using
the solution proposed by Di Fonzo and Marini (2011), can be called with
the [`grp()`](https://rjdverse.github.io/rjd3bench/reference/grp.md)
function. An alternative objective function as those suggested by
Daalmans et al (2018) can also be considered. The
[`grp()`](https://rjdverse.github.io/rjd3bench/reference/grp.md)
function returns the high frequency series benchmarked with the GRP
method.

``` r

# Example: use GRP method for benchmarking
Y <- ts(qna_data$B1G_Y_data[, "B1G_HH"], frequency = 1, start = c(2009, 1))
y_den0 <- denton(t = Y, nfreq = 4)
x <- y_den0 + rnorm(n = length(y_den0), mean = 0, sd = 10)

y_grpf <- grp(s = x, t = Y)
y_grpl <- grp(s = x, t = Y, objective = "Log")
```

### Cubic splines

Cubic splines are piecewise cubic polynomial functions used for
interpolation. The individual polynomial segments are linked together at
the observed data points, known as knots, in a way that ensures
smoothness. In the context of benchmarking, cubic splines are used to
interpolate lower-frequency data to obtain higher-frequency estimates.

Following Burden and Faires (1997), cubic splines are defined using the
following shifted polynomial representation:
``` math
S_j(u) = a_j + b_j(u-u_j) + c_j(u-u_j)^2 + d_j(u-u_j)^3,
\quad j = 1, \ldots, K-1, 
```
where $`K`$ denotes the number of knots. The $`4(K-1)`$ unknown
coefficients are derived by requiring the spline to pass through the
observed data points while ensuring continuity of the function and its
first two derivatives at the knots. Natural boundary conditions,
requiring zero second derivatives at both endpoints, are additionally
imposed to uniquely determine the spline. See Burden and Faires (1997)
for a detailed mathematical derivation.

Let $`Y_T`$, $`T=1,\ldots,m`$, denote the low-frequency benchmarks,
$`x_t`$, $`t=1,\ldots,n`$, the high-frequency preliminary values or
indicator (when available), and $`y_t`$ the unknown high-frequency
target series.

Cubic spline interpolation is performed on a set of points
$`(u_j,v_j)`$, where $`u_j`$ denotes the position of the knots and
$`v_j`$ the corresponding values to be interpolated. The construction of
these points depends on the conversion mode and the availability of a
high-frequency indicator.

Four cases are distinguished:

1.  ***Conversion = ‘Last’, ‘First’ or ‘UserDefined’, without an
    indicator:*** The spline is fitted directly to the observed
    benchmarks, with $`(u_j,v_j)=(t_j,Y_j)`$, where $`t_j`$ denotes the
    high-frequency position associated with benchmark $`j`$. The
    high-frequency estimates are obtained by evaluating the spline at
    the missing positions.

2.  ***Conversion = ‘Last’, ‘First’ or ‘UserDefined’, with an
    indicator:*** The spline is applied to the Benchmark-to-Indicator
    (BI) ratios, with
    $`(u_j,v_j)=\left(t_j,\frac{Y_j}{x_{t_j}}\right)`$. The interpolated
    BI ratios are then multiplied by the high-frequency indicator to
    obtain the benchmarked series.

3.  ***Conversion = ‘Sum’ or ‘Average’, without an indicator:*** The
    spline is applied to the cumulative low-frequency benchmarks. Define
    $`C_j=\sum_{k=1}^{j}Y_k`$, with $`C_0=0`$. The spline is fitted
    through the points $`(u_j,v_j)=(jr,C_j)`$ where $`r`$ is the
    frequency conversion ratio. The high-frequency estimates are
    obtained as successive differences of the interpolated cumulative
    spline. For average conversion, the resulting estimates are
    multiplied by $`r`$.

4.  ***Conversion = ‘Sum’ or ‘Average’, with an indicator:*** The spline
    is applied to the cumulative low-frequency benchmarks as a function
    of the cumulative high-frequency indicator. Define
    $`X_t=\sum_{k=1}^{t}x_k`$, with $`X_0=0`$. The spline is fitted
    through the points $`(u_j,v_j)=(X_{jr},C_j)`$. The high-frequency
    estimates are obtained as successive differences of the interpolated
    cumulative spline. For average conversion, the resulting estimates
    are multiplied by $`r`$. This fourth approach can be interpreted as
    proportional disaggregation with a time-varying coefficient:
    $`y_t=\beta_t x_t`$, where
    $`\beta_t=\frac{S(X_t)-S(X_{t-1})}{x_t}`$, with $`x_t\neq0`$. The
    resulting estimates reflect the movements of the high-frequency
    indicator while preserving the low-frequency aggregation
    constraints.

Finally, cubic splines do not inherently specify how values should be
estimated outside the range of observed knots. In this implementation,
linear extrapolation is performed using the slope of the spline at the
corresponding endpoint.

The method can be called through the
[`cubicspline()`](https://rjdverse.github.io/rjd3bench/reference/cubicspline.md)
function. The
[`cubicspline()`](https://rjdverse.github.io/rjd3bench/reference/cubicspline.md)
function returns the high frequency series benchmarked with cubic spline
method.

``` r

# Example: use of cubic splines for benchmarking
Y <- ts(qna_data$B1G_Y_data[, "B1G_HH"], frequency = 1, start = c(2009, 1))

y_cs1 <- cubicspline(t = Y, nfreq = 4, conversion = "Sum") # without a high frequency preliminary series (case 3)

x <- y_cs1 + rnorm(n = length(y_cs1), mean = 0, sd = 10)
y_cs2 <- cubicspline(s = x, t = Y, conversion = "Sum") # with a high frequency preliminary series (case 4)
```

### Cholette

Cholette method is based on a benchmarking methodology developed at
Statistics Canada. It is a generalized method relying on the principle
of movement preservation that encompasses other benchmarking methods.
The Denton method (both the AFD and PFD variants), as well as the naive
pro-rating method, emerge as particular cases of the Cholette method.

Let $`Y_T`$, $`T=1,...,m`$, and $`x_t`$, $`t=1,...,n`$, be, respectively
the temporal benchmarks and the high-frequency preliminary values of an
unknown target variable $`y_t`$. The objective function of the Cholette
method is as follows (Quenneville et al, 2006):

``` math
f(x) = (1-\rho^2) \left(\frac{x_1 - y_1}{|x_1|^\lambda}\right)^2 + \sum_{t=2}^{n}\left[\left(\frac{x_t - y_t}{|x_t|^\lambda}\right) - \rho \left(\frac{x_{t-1} - y_{t-1}}{|x_{t-1}|^\lambda}\right)\right]^2
```

This objective function is minimized subject to the temporal aggregation
constraints $`\sum_{t \in T} y_t = Y_T`$, $`T=1,...,m`$ (flows
variables). The method is driven by a couple of parameters:

- The smoothing parameter $`\rho`$ ($`0 \leq \rho \leq 1`$), which
  determines the degree of movement preservation. Values close to 0
  favour preservation of the level of the preliminary series, whereas
  values close to 1 favour preservation of its movement. For instance,
  in the multiplicative case ($`\lambda = 1`$), values of $`\rho`$ close
  to 1 tend to preserve period-to-period growth rates, as it penalizes
  variations in the benchmark-to-indicator (BI) ratios (see
  [Denton](#denton)).

- The adjustment model parameter $`\lambda`$,
  ($`\lambda \in \mathbb{R}`$), which determines how discrepancies are
  allocated. With $`\lambda = 0`$, discrepancies are distributed
  equally, regardless of the series values (additive model). With
  $`\lambda = 1`$, larger values absorb a greater share of the
  adjustment (multiplicative model). Intermediate values (e.g.,
  $`\lambda = 0.5`$) provide a compromise between the additive and
  multiplicative cases. The naive pro-rating method is obtained by
  setting $`\lambda = 0.5`$ and $`\rho = 0`$.

Cholette method also provides for the possibility of considering a bias
correction factor, which is the expected discrepancy between the
benchmarks and the high-frequency preliminary series. The additive and
multiplicative bias correction factor are estimated respectively as:

``` math
\begin{aligned}
b_a &= \frac{\sum_{T=1}^{m}{Y_T} - \sum_{T=1}^{m}{\sum_{t\in T}x_t}}{m} \\
b_m &= \frac{\sum_{T=1}^{m}{Y_T}}{\sum_{T=1}^{m}{\sum_{t\in T}x_t}}
\end{aligned}
```

If a bias correction factor is considered, the preliminary series is
re-scaled in the objective function above: $`x_t^*`$ replaces $`x_t`$,
where $`x_t^*=b_a+x_t`$ in the additive case and
$`x_t^*=b_m \times x_t`$ in the multiplicative case. The rationale for
considering a bias correction factor with this method is provided in
Dagum and Cholette (2006, Ch. 6). It mainly impacts the observations at
the end of the series that are not covered by a benchmark. In
particular, when $`\rho < 1`$, the Benchmark-to-Indicator ratios (BI
ratios) at the end of the series converge to the bias correction factor.
By default, no bias is considered, meaning that we do not expected a
systematic bias between the benchmarks and the preliminary series
($`b_a = 0`$ or $`b_m = 1`$).

Cholette method has been widely used to benchmark seasonally adjusted
series to annual totals derived from the raw series. For this purpose,
Quenneville et al (2006) argues that an undesirable feature of the
Denton PFD method is that it repeats the last BI ratio for the
observations at the end of the series that are not covered by a
benchmark. For observations without a benchmark, the best estimate of
the BI-ratio is the estimated value of the bias; so, repeating the last
value is not appropriate. Instead, to obtain a smooth transition from
this last BI-ratio to the bias, one can set $`\rho < 1`$. For
observations with a benchmark, the BI-ratios are closer to those
obtained with the Denton PFD method ($`\lambda = 1`$) and smoother when
$`\rho \to 1`$. As a pragmatic benchmarking method routinely applicable
to large numbers of seasonal time series, Dagum and Cholette (2006)
recommend the proportional benchmarking method ($`\lambda = 1`$) with a
value of $`\rho = 0.90`$ for monthly series and $`\rho = 0.90^3= 0.729`$
for quarterly series. An alternative would be to estimate the
autocorrelation structure of the error instead of using those default
values.

Cholette method can be called with the
[`cholette()`](https://rjdverse.github.io/rjd3bench/reference/cholette.md)
function. The
[`cholette()`](https://rjdverse.github.io/rjd3bench/reference/cholette.md)
function returns the high frequency series benchmarked with the Cholette
method. Note that, in this package, it is estimated based on an
equivalent state space representation of the objective function
described above.

``` r

# Example: use Cholette method for benchmarking
Y <- ts(qna_data$B1G_Y_data[, "B1G_HH"], frequency = 1, start = c(2009, 1))
xn <- c(denton(t = Y, nfreq = 4) + rnorm(n = length(Y) * 4, mean = 0, sd = 10), 5750, 5800)
x <- ts(xn, start = start(Y), frequency = 4)

y_cho1 <- cholette(s = x, t = Y, rho = 0.729, lambda = 1, bias = "Multiplicative")  # proportional benchmarking
y_cho2 <- cholette(s = x, t = Y, rho = 0.729, lambda = 1) # proportional benchmarking with no bias (assuming bm=1)
y_cho3 <- cholette(s = x, t = Y, rho = 0.729, lambda = 0, bias = "Additive")  # additive benchmarking
y_cho4 <- cholette(s = x, t = Y, rho = 1, lambda = 1) # Denton PFD
y_cho5 <- cholette(s = x, t = Y, rho = 0, lambda = 0.5) # pro-rating
```

## Reconciliation and multivariate temporal disaggregation

### Multivariate Cholette

This is a multivariate extension of the [Cholette benchmarking
method](#cholette) which can be used for the purpose of reconciliation.
While standard benchmarking methods consider one time series at a time,
reconciliation techniques aim to restore consistency in a system of time
series with regards to both temporal and contemporaneous (or accounting)
constraints. Reconciliation techniques are typically needed when the
total and its components are estimated independently (the so-called
direct approach). The multivariate Cholette method relies on the
principle of movement preservation and encompasses other reconciliation
methods such as the multivariate Denton method.

Let

- $`Y_{i,T}`$, $`i=1,...,I`$, $`T=1,...,m`$, be the set of temporal
  benchmarks,
- $`z_{k,t}`$, $`k=1,...,K`$, $`t=1,...,n`$, be the set of
  contemporaneous constraints,
- $`x_{i,t}`$ be the high-frequency preliminary values of the set of the
  unknown target variables $`y_{i,t}`$.

The objective function of the multivariate Cholette method is:

``` math
f(x) = (1-\rho^2) \sum_{i=1}^{I}\left(\frac{x_{i,1} - y_{i,1}}{|x_{i,1}|^\lambda}\right)^2 + \sum_{i=1}^{I}\sum_{t=2}^{n}\left[\left(\frac{x_{i,t} - y_{i,t}}{|x_{i,t}|^\lambda}\right) - \rho \left(\frac{x_{i,t-1} - y_{i,t-1}}{|x_{i,t-1}|^\lambda}\right)\right]^2
```

This objective function is minimized subject to

- the temporal aggregation constraints
  $`Y_{i,T} = \sum_{t\in T} y_{i,t}`$,
- the contemporaneous constraints given by
  $`z_{k,t} = \sum_{j\in J_k}\omega_{k,j}y_{j,t}`$.

Consistency between the temporal aggregation constraints and the
contemporaneous constraints is required (see the consistency check in
the example).

The method may also be applied in the absence of temporal aggregation
constraints. The contemporaneous constraints are then imposed by
altering the dynamic movements of the series as little as possible.
Conversely, the absence of contemporaneous constraint is less relevant,
as this is just equivalent to applying the univariate Cholette method to
each of the preliminary series separately.

In addition to binding contemporaneous constraints, non-binding
constraints can be specified through the `ccvector` argument. For
example, instead of imposing the binding constraint $`z_1=x_1+x_2+x_3`$,
one may write $`0=x_1+x_2+x_3-z_1`$, thereby allowing $`z_1`$ to be
adjusted as $`x_1`$, $`x_2`$ and $`x_3`$. Note that weights may also be
introduced if necessary.

The implementation of the multivariate Cholette method assumes additive
conversion and does not provide a dedicated argument to specify the
conversion type. Nevertheless, average conversion can still be handled
straightforwardly by pre-multiplying the temporal benchmarks and the
contemporaneous constraints by the frequency ratio and the number of
series, respectively.

As in the univariate case, the multivariate Cholette method is driven by
a couple of parameters:

- The smoothing parameter $`\rho`$ ($`0 \leq \rho \leq 1`$), which
  determines the degree of movement preservation. Values close to 0
  favour preservation of the level of the preliminary series, whereas
  values close to 1 favour preservation of its movement. For instance,
  in the multiplicative case ($`\lambda = 1`$), values of $`\rho`$ close
  to 1 tend to preserve period-to-period growth rates, as it penalizes
  variations in the benchmark-to-indicator (BI) ratios (see
  [Denton](#denton)). Although setting $`\rho = 1`$ is an option, it
  should be used with caution in a multivariate context. This is because
  contemporaneous constraints, combined with the fact that pure movement
  preservation specifies nothing about the level of the individual
  reconciled series, may sometimes produce substantial differences in
  level between the preliminary and the benchmarked series. This is
  especially true in the absence of temporal constraints where strong
  movement preservation should not be pursued during reconciliation.

- The adjustment model parameter $`\lambda`$,
  ($`\lambda \in \mathbb{R}`$), which determines how discrepancies are
  allocated. Typical choices include $`\lambda = 0`$ (additive model),
  $`\lambda = 0.5`$ and $`\lambda = 1`$ (multiplicative model). With
  $`\lambda = 0`$, discrepancies are distributed equally, regardless of
  the series level. With $`\lambda = 1`$, larger values and series
  absorb a greater share of the adjustment. The two cases
  $`(\lambda = 0, \rho = 1)`$ and $`(\lambda = 1, \rho = 1)`$ correspond
  to the multivariate extension of the [Denton AFD and Denton PFD
  method](#denton), respectively. Choosing $`\lambda = 0.5`$ provides a
  compromise between the additive and multiplicative approaches, and
  results in discrepancies being allocated in proportion to the
  preliminary series. As in the univariate [Cholette method](#cholette),
  the naive pro-rating method is obtained by setting $`\lambda = 0.5`$
  and $`\rho = 0`$.

The multivariate Cholette method can be called with the
[`multivariatecholette()`](https://rjdverse.github.io/rjd3bench/reference/multivariatecholette.md)
function. The
[`multivariatecholette()`](https://rjdverse.github.io/rjd3bench/reference/multivariatecholette.md)
function returns a list of benchmarked series, fulfilling both the
contemporary and the temporal constraints (if any). Note that, in this
package, the benchmarked series are estimated based on an equivalent
state space representation of the objective function described above.

``` r

# Example: use the multivariate Cholette method for reconciliation
x1 <- ts(c(7, 7.2, 8.1, 7.5, 8.5, 7.8, 8.1, 8.4), frequency = 4, start = c(2010, 1))
x2 <- ts(c(18, 19.5, 19.0, 19.7, 18.5, 19.0, 20.3, 20.0), frequency = 4, start = c(2010, 1))
x3 <- ts(c(1.5, 1.8, 2, 2.5, 2.0, 1.5, 1.7, 2.0), frequency = 4, start = c(2010, 1))

z <- ts(c(27.1, 29.8, 29.9, 31.2, 29.3, 27.9, 30.9, 31.8), frequency = 4, start = c(2010, 1))

Y1 <- ts(c(30.0, 30.6), frequency = 1, start = c(2010, 1))
Y2 <- ts(c(80.0, 81.2), frequency = 1, start = c(2010, 1))
Y3 <- ts(c(8.0, 8.1), frequency = 1, start = c(2010, 1))

### check consistency between temporal and contemporaneous constraints
lfs <- cbind(Y1, Y2, Y3)
as.numeric(rowSums(lfs) - stats::aggregate.ts(z)) # should all be 0
#> [1] 0 0

data_list <- list(x1 = x1, x2 = x2, x3 = x3, z = z, Y1 = Y1, Y2 = Y2, Y3 = Y3)
tc <- c("Y1 = sum(x1)", "Y2 = sum(x2)", "Y3 = sum(x3)") # temporal constraints
cc <- "z = x1+x2+x3" # (binding) contemporaneous constraint
cc_nb <- "0 = x1+x2+x3-z" # non-binding contemporaneous constraint

rec1 <- multivariatecholette(xlist = data_list, tcvector = tc, ccvector = cc) # default values for rho and lambda
print(rec1)
#> $x1
#>          Qtr1     Qtr2     Qtr3     Qtr4
#> 2010 7.069397 7.385899 8.058519 7.486185
#> 2011 7.961343 6.987044 7.570753 8.080860
#> 
#> $x2
#>          Qtr1     Qtr2     Qtr3     Qtr4
#> 2010 18.55572 20.58942 19.80927 21.04559
#> 2011 19.16716 19.25396 21.37039 21.40849
#> 
#> $x3
#>          Qtr1     Qtr2     Qtr3     Qtr4
#> 2010 1.474880 1.824683 2.032208 2.668230
#> 2011 2.171499 1.658994 1.958861 2.310646
rec2 <- multivariatecholette(xlist = data_list, tcvector = tc, ccvector = cc, rho = 0.5, lambda = 0.5) # trade-off values for rho and lambda
rec3 <- multivariatecholette(xlist = data_list, tcvector = tc, ccvector = cc, rho = 1) # Denton
rec4 <- multivariatecholette(xlist = data_list, tcvector = tc, ccvector = cc, rho = 0.729) # Cholette
rec5 <- multivariatecholette(xlist = data_list, tcvector = NULL, ccvector = cc) # no temporal constraints
rec6 <- multivariatecholette(xlist = data_list, tcvector = tc, ccvector = cc_nb) # non-binding contemporaneous constraint
```

### Multivariate Chow-Lin and Fernandez

Temporal disaggregation is traditionally carried out on a univariate
basis, considering one time series at a time. The main limitation of
this approach is that it ignores the relationships that may exist across
series. This becomes particularly an issue with direct estimations when
contemporaneous or accounting constraints must be satisfied. The
multivariate Chow-Lin and Fernandez models, with the latter also
commonly referred to as the multivariate random walk model, are
straightforward extensions of the [univariate Chow-Lin and
Fernandez](#chowlin) models. They can be used to simultaneously
disaggregate a system of time series while satisfying contemporaneous or
accounting constraints, thereby ensuring consistency across all series
and constraints.

Let

- $`Y_{i,T}`$, $`i=1,...,I`$, $`T=1,...,m`$, be the set of temporal
  benchmarks,
- $`z_{k,t}`$, $`k=1,...,K`$, $`t=1,...,n`$, be the set of
  contemporaneous constraints,
- $`y_{i,t}`$, $`i=1,...,I`$, $`t=1,...,n`$, be the set of the unknown
  target variables to estimate,
- $`x_{i,t}`$, $`i=1,...,I`$, $`t=1,...,n`$, be the set of indicators
  related to the corresponding target variables.

The multivariate Chow-Lin and Fernandez models are defined as:

``` math
\begin{align}
y_{i,t} &= \sum_{j=1}^{P_i}{x_{j,t} \beta_{j,i}} + u_{i,t} \\
u_{i,t} &= \rho_i u_{i, t-1} + \eta_{i,t}, \qquad \eta_{i,t} \sim \mathrm{NID}(0,\Sigma)
\end{align}
```

where:

- $`\rho_i = 1`$ (Fernandez), or $`|\rho_i| < 1`$ (Chow-Lin),

- $`\beta_{j,i}`$ is the coefficient linking indicator $`j`$ to variable
  $`i`$,

- $`u_{i,t}`$ is the error term related to variable $`i`$

This is subject to both:

- the temporal aggregation constraints:
  $`Y_{i,T} = \sum_{t \in T} {y_{i,t}}`$,

- the contemporaneous constraints:
  $`z_{k,t} = \sum_{j \in J_k}\omega_{k,j}y_{j,t}`$.

Consistency between the temporal aggregation constraints and the
contemporaneous constraints is required (see the consistency check in
the example).

In this package, the multivariate Chow-Lin and Fernandez methods are
estimated using an equivalent state-space representation of the
underlying model. Although mathematically equivalent to the classical
matrix formulation, this representation has some implications for the
model parametrization, as in the univariate case. In particular, the
remarks regarding the “hidden” constant term in the [univariate
Fernandez](#chowlin) model also apply in the multivariate case.

In addition to binding contemporaneous constraints, non-binding
constraints can be specified through the `ccdefinition` argument. For
example, instead of imposing the binding constraint $`z_1=x_1+x_2+x_3`$,
one may write $`0=x_1+x_2+x_3-z_1`$, thereby allowing $`z_1`$ to be
adjusted as $`x_1`$, $`x_2`$ and $`x_3`$. Note that weights may also be
introduced if necessary.

The implementation of the multivariate Chow-Lin and Fernandez models
assumes additive conversion and does not provide a dedicated argument to
specify the conversion type. Nevertheless, average conversion can still
be handled straightforwardly by pre-multiplying the temporal benchmarks
and the contemporaneous constraints by the frequency ratio and the
number of series, respectively.

The use of multivariate Chow-Lin and Fernandez models have several
important implications relative to their univariate counterparts and the
two-step approach (in which univariate temporal disaggregation
techniques are carried out first and a reconciliation method, such as
the [multivariate Cholette](#multicholette), is applied in a second
stage to restore contemporaneous constraints):

1.  The information embedded in the contemporaneous constraints is taken
    into account when estimating the regression coefficients. As a
    result, unlike in the univariate case where the coefficients are
    estimated solely from low-frequency observations, the coefficient
    estimates in the multivariate framework are also influenced by the
    contemporaneous constraints. Consequently, the estimated
    coefficients may change slightly when the series is extended with
    additional high-frequency observations, provided that the
    contemporaneous constraints are updated accordingly.

2.  In the two-step approach, discrepancies arising from contemporaneous
    constraints are typically distributed in a pre-determined way, often
    proportionally. In contrast, the multivariate Chow-Lin and Fernandez
    models have the advantage of accounting specifically for the
    precision of the disaggregated series, since they are adjusted based
    on the relative variance of the innovations, more reliable series
    being adjusted less than less reliable ones.

3.  Cross-series covariance may also be captured into the estimation
    process.

Points (2) and (3) highlight the predominant role played by $`\Sigma`$,
the variance-covariance matrix of the innovations. This matrix may be
provided by the user, either exactly or up to a scaling factor (see
below). But, by default, it is estimated empirically using the sample
variance-covariance matrix of the residuals obtained from the
corresponding univariate models. When necessary, the covariance terms
can be eliminated by constraining $`\Sigma`$ to be diagonal.

As an alternative, a shrinkage estimator of the variance-covariance
matrix may be employed. The rationale is that the sample
variance-covariance matrix can be a poor estimator of the true matrix
when the number of observations $`n`$ is small relative to the number of
variables $`p`$, leading to substantial estimation error. Moreover, when
$`n`$ is too small compared to $`p`$, it cannot even be calculated. The
shrinkage estimator addresses these issues and always returns a
well-conditioned and positive definite matrix. The algorithm implemented
here is based on the paper of Schafer and Strimmer (2005, Target D). The
covariance terms (while leaving the variance unchanged) are pulled
downwards or ‘shrunk’, thereby moving the estimator closer to a diagonal
matrix. The degree of shrinkage, given by the shrinkage parameter
$`\lambda`$, is determined by the variability of the sample correlation
matrix, with greater shrinkage applied when the estimates are less
stable.

Let $`s_{ij}`$ and $`s_{ij}^*`$ denote the sample and shrinkage
covariance estimates, respectively, and $`r_{ij}`$ and $`r_{ij}^*`$
their correlation counterparts. Then,

``` math
s_{ij}^* = r_{ij}^* \sqrt{v_i v_j}
```
with
``` math
r_{ij}^* = (1 - \hat{\lambda})r_{ij}
```
and
``` math
\hat{\lambda} = \min\left\{ 1,\, \frac{\sum_{i \ne j} \widehat{\operatorname{Var}}(r_{ij})} {\sum_{i \ne j} r_{ij}^{2}} \right\}
```

Alternative shrinkage estimators can also be considered. For instance,
shrinkage may be applied not only to the covariance terms but also to
the variances. This option is not implemented in the package, but it can
be achieved using other packages such as **‘corpcor’**, with the
resulting variance-covariance matrix supplied by the user through the
`var.matrix` argument.

As mentioned earlier, the variance-covariance matrix of the innovations
that is considered can be assumed to correspond either exactly to the
true matrix, or only up to a multiplicative scaling factor. When
$`\Sigma`$ is estimated empirically from the residuals of the
corresponding univariate models, as is done by default, the former
assumption seems a natural choice. However, when $`\Sigma`$ is supplied
by the user, accounting for an unknown scaling factor may be more
appropriate. Setting `rescale.variance = TRUE` rescales the variance of
the estimates using the residuals of the multivariate model. While this
option does not affect the disaggregated series themselves, it does
influence the standard errors associated with both the disaggregated
series and the estimated coefficients.

The multivariate Chow-Lin and Fernandez methods can be called with the
[`multivariatechowlin()`](https://rjdverse.github.io/rjd3bench/reference/multivariatechowlin.md)
function. The output of the
[`multivariatechowlin()`](https://rjdverse.github.io/rjd3bench/reference/multivariatechowlin.md)
function contains the disaggregated series and the most important
information about the multivariate regression including the estimates of
model coefficients, the variance-covariance matrix of the innovations
and the decomposition of the disaggregated series. Standard
[`print()`](https://rdrr.io/r/base/print.html) and
[`summary()`](https://rdrr.io/r/base/summary.html) methods are also
available for the resulting object.

``` r

# Example: multivariate Chow-Lin and Fernandez models

# Low-frequency data
Y1 <- ts(c(30.0, 30.6, 31.2, 31.6), frequency = 1, start = c(2010, 1))
Y2 <- ts(c(80.0, 81.2, 82.5, 82.6), frequency = 1, start = c(2010, 1))
Y3 <- ts(c(8.0, 8.1, 8.2, 8.2), frequency = 1, start = c(2010, 1))
lf_series <- list(y1 = Y1, y2 = Y2, y3 = Y3)

# Contemporaneous constraint
z <- ts(c(27.1, 29.8, 29.9, 31.2, 29.4, 27.9, 30.9, 31.7, 29.2, 30.2, 30.6, 31.9, 29.3, 30.4, 30.7, 32.0), frequency = 4, start = c(2010, 1))

# High-frequency indicators
x11 <- ts(c(7.0, 7.2, 8.1, 7.5, 8.5, 7.8, 8.1, 8.4, 8.6, 7.8, 8.0, 8.3, 8.7, 7.9, 8.0, 8.6), frequency = 4, start = c(2010, 1))
x12 <- ts(c(18.0, 19.5, 19.0, 19.7, 18.5, 19.0, 20.3, 20.0, 18.6, 19.5, 20.4, 20.1, 18.7, 19.1, 20.4, 20.8), frequency = 4, start = c(2010, 1))
x2 <- NULL
x3 <- ts(c(1.5, 1.8, 2.0, 2.5, 2.0, 1.5, 1.7, 2.1, 2.1, 1.6, 1.6, 2.2, 2.3, 1.7, 1.9, 2.3), frequency = 4, start = c(2010, 1))
indic_series <- list(y1 = list(x11, x12), y2 = NULL, y3 = x3)

# Check consistency between temporal and contemporaneous constraints
as.numeric(rowSums(cbind(Y1, Y2, Y3)) - stats::aggregate.ts(z)) # should all be 0
#> [1]  0.000000e+00  1.421085e-14  0.000000e+00 -1.421085e-14

# Estimate models and get results

## Mix Chow-Lin and Fernandez definitions

### with var-cov matrix estimated from the univariate models, assuming zero covariances
mtd1 <- multivariatechowlin(
    series = lf_series,
    constant = c(FALSE, FALSE, TRUE),
    trend = c(FALSE, FALSE, FALSE),
    indicators = indic_series,
    ccseries = list(z = z),
    ccdefinition = "z=y1+y2+y3",
    freq = 4L,
    rho = c(0.85, 1.0, 0.9),
    var = "fromUnivariate",
    var.includeCov = FALSE,
    var.shrinkCov = FALSE
)

mtd1$estimation$var$vcov # variance-covariance matrix of the innovations
#>             [,1]       [,2]         [,3]
#> [1,] 0.001433366 0.00000000 0.0000000000
#> [2,] 0.000000000 0.01248872 0.0000000000
#> [3,] 0.000000000 0.00000000 0.0008793077
do.call(cbind, mtd1$estimation$disagg) # disaggregated series
#>               y1       y2       y3
#> 2010 Q1 6.939861 19.07979 1.080352
#> 2010 Q2 7.943542 20.14422 1.712236
#> 2010 Q3 7.103801 20.64915 2.147051
#> 2010 Q4 8.012796 20.12684 3.060361
#> 2011 Q1 6.722478 20.39456 2.282963
#> 2011 Q2 7.460648 19.08720 1.352157
#> 2011 Q3 8.389319 20.65066 1.860018
#> 2011 Q4 8.027555 21.06758 2.604862
#> 2012 Q1 6.733189 19.97505 2.491760
#> 2012 Q2 7.940522 20.65187 1.607612
#> 2012 Q3 8.411698 20.64922 1.539082
#> 2012 Q4 8.114591 21.22386 2.561545
#> 2013 Q1 6.795370 19.97402 2.530611
#> 2013 Q2 7.800783 21.12535 1.473870
#> 2013 Q3 8.533515 20.43936 1.727128
#> 2013 Q4 8.470332 21.06128 2.468392

### using a shrinkage estimator for covariance
mtd2 <- multivariatechowlin(
    series = lf_series,
    constant = c(FALSE, FALSE, TRUE),
    trend = c(FALSE, FALSE, FALSE),
    indicators = indic_series,
    ccseries = list(z = z),
    ccdefinition = "z=y1+y2+y3",
    freq = 4L,
    rho = c(0.85, 1.0, 0.9),
    var = "fromUnivariate",
    var.includeCov = TRUE,
    var.shrinkCov = TRUE
)

## Multivariate random walk model (multivariate Fernandez)

### with var-cov matrix provided by the user
mtd3 <- multivariatechowlin(
    series = lf_series,
    constant = FALSE,
    trend = FALSE,
    indicators = indic_series,
    ccseries = list(z = z),
    ccdefinition = "z=y1+y2+y3",
    freq = 4L,
    rho = 1.0,
    var = "userDefined",
    var.matrix = matrix(
        c(
            5, 2, 1,
            2, 10, 2,
            1, 2, 3
        ),
        nrow = 3,
        byrow = TRUE
    ),
    rescale.variance = TRUE
)
```

## Calendarization

### Calendarization with Denton

Time series data do not always coincide with calendar periods (e.g.,
fiscal years starting in March-April or retail data collected in
non-monthly intervals). Calendarization is the process of transforming
the values of a flow time series observed over varying time intervals
into values that cover given calendar intervals such as month, quarter
or year.

The calendarization process involves two steps:

- Temporal disaggregation of the observed data into daily values using
  or not an indicator
- Aggregation of the resulting daily values into the desired calendar
  reference periods.

Based on the paper from Quenneville et al (2012), the temporal
disaggregation step is performed by considering a state-space
representation of the Denton proportional first difference (PFD) method.
Recall the objective function of the (modified) Denton PFD method

``` math
min_{y_t}\sum^n_{t=2}\left[\frac{y_t}{x_t}-\frac{y_{t-1}}{x_{t-1}}\right]^2
```

which is minimized under the temporal aggregation constraints

``` math
\sum_{t\in l} y_t = Y_l
```

$`Y_l`$, $`l=1,...,q`$, are the observed values to be distributed and
$`x_t`$, $`t=1,...,n`$ are the daily indicator values that represent the
daily movement of the unknown target variable $`y_t`$. In the absence of
such information, a constant indicator (say, a vector of 1) is used
instead.

The calendarization process can be called with the
[`calendarization()`](https://rjdverse.github.io/rjd3bench/reference/calendarization.md)
function. By default, a constant indicator is considered which means
that the daily level of activity is assumed to be constant. To include
an indicator into the disaggregation process, the function parameter
`dailyweights` has to be filled. If provided, the daily indicator values
(or weights) should reflect the daily level of activity that may be
varying in function for instance of seasonality, trading day or other
calendar effects such as public holidays.

The
[`calendarization()`](https://rjdverse.github.io/rjd3bench/reference/calendarization.md)
function returns a list with the final aggregated results (after running
the two steps process described above) and their associated errors, as
well as the disaggregated daily values (after running the first step
only) and their associated errors.

``` r

# Example of calendarization (from Quenneville et al (2012))

## Observed data
obs <- list(
    list(start = "2009-02-18", end = "2009-03-17", value = 9000),
    list(start = "2009-03-18", end = "2009-04-14", value = 5000),
    list(start = "2009-04-15", end = "2009-05-12", value = 9500),
    list(start = "2009-05-13", end = "2009-06-09", value = 7000)
)

## calendarization in absence of daily indicator values (or weights)
cal_1 <- calendarization(obs, 12, end = "2009-06-30", dailyweights = NULL, stde = TRUE)

ym_1 <- cal_1$rslt
eym_1 <- cal_1$erslt
yd_1 <- cal_1$days
eyd_1 <- cal_1$edays
print(cal_1)
#> $rslt
#>           Feb      Mar      Apr      May      Jun
#> 2009 4012.553 7370.539 7842.402 9330.171 6399.954
#> 
#> $erslt
#>            Feb       Mar       Apr       May       Jun
#> 2009  676.8338 1043.7496  968.7933  995.9412 3550.8251
#> 
#> $start
#> [1] "2009-02-18"
#> 
#> $days
#>   [1] 372.6235 372.2312 371.4466 370.2697 368.7005 366.7390 364.3852 361.6391
#>   [9] 358.5008 354.9701 351.0471 346.7318 342.0242 336.9244 331.4322 325.5477
#>  [17] 319.2709 312.6019 305.5405 298.0868 290.2409 282.0026 273.3720 264.3492
#>  [25] 254.9340 245.1266 234.9268 224.3348 213.3504 203.2359 193.9911 185.6162
#>  [33] 178.1111 171.4757 165.7102 160.8145 156.7886 153.6325 151.3463 149.9298
#>  [41] 149.3831 149.7062 150.8992 152.9619 155.8945 159.6968 164.3690 169.9110
#>  [49] 176.3228 183.6044 191.7558 200.7770 210.6680 221.4288 233.0594 245.5598
#>  [57] 258.9301 271.5329 283.3684 294.4365 304.7372 314.2706 323.0366 331.0352
#>  [65] 338.2664 344.7303 350.4268 355.3559 359.5176 362.9119 365.5389 367.3985
#>  [73] 368.4907 368.8156 368.3731 367.1632 365.1859 362.4412 358.9292 354.6498
#>  [81] 349.6030 343.7889 337.2073 329.8584 321.7421 313.9157 306.3792 299.1325
#>  [89] 292.1757 285.5087 279.1317 273.0444 267.2471 261.7396 256.5220 251.5943
#>  [97] 246.9564 242.6084 238.5502 234.7820 231.3036 228.1150 225.2164 222.6075
#> [105] 220.2886 218.2595 216.5203 215.0710 213.9115 213.0419 212.4622 212.1723
#> [113] 212.1723 212.1723 212.1723 212.1723 212.1723 212.1723 212.1723 212.1723
#> [121] 212.1723 212.1723 212.1723 212.1723 212.1723 212.1723 212.1723 212.1723
#> [129] 212.1723 212.1723 212.1723 212.1723 212.1723
#> 
#> $edays
#>   [1] 106.04375  99.49037  93.19163  87.19528  81.55608  76.33618  71.60463
#>   [8]  67.43533  63.90280  61.07500  59.00370  57.71406  57.19647  57.40389
#>  [15]  58.25611  59.64934  61.46758  63.59274  65.91141  68.31836  70.71733
#>  [22]  73.02015  75.14490  77.01353  78.54922  79.67335  80.30210  80.34199
#>  [29]  79.68387  78.46862  76.80885  74.80648  72.55704  70.15289  67.68544
#>  [36]  65.24646  62.92847  60.82369  59.02143  57.60353  56.63829  56.17375
#>  [43]  56.23197  56.80603  57.86077  59.33703  61.15798  63.23571  65.47675
#>  [50]  67.78577  70.06745  72.22672  74.16780  75.79212  76.99524  77.66246
#>  [57]  77.66246  76.99524  75.79212  74.16780  72.22672  70.06745  67.78577
#>  [64]  65.47675  63.23571  61.15798  59.33703  57.86077  56.80603  56.23197
#>  [71]  56.17375  56.63829  57.60353  59.02143  60.82369  62.92847  65.24646
#>  [78]  67.68544  70.15289  72.55704  74.80648  76.80885  78.46862  79.68387
#>  [85]  80.34199  80.30210  79.67335  78.54922  77.01353  75.14490  73.02015
#>  [92]  70.71733  68.31836  65.91141  63.59274  61.46758  59.64934  58.25611
#>  [99]  57.40389  57.19647  57.71406  59.00370  61.07500  63.90280  67.43533
#> [106]  71.60463  76.33618  81.55608  87.19528  93.19163  99.49037 106.04375
#> [113] 112.81028 119.19330 125.25145 131.02980 136.56387 141.88225 147.00836
#> [120] 151.96164 156.75848 161.41284 165.93670 170.34046 174.63320 178.82292
#> [127] 182.91670 186.92085 190.84100 194.68223 198.44912 202.14583 205.77613

## calendarization in presence of daily indicator values (or weights)
x <- rep(c(1.0, 1.2, 1.8, 1.6, 0.0, 0.6, 0.8), 19)
cal_2 <- calendarization(obs, 12, end = "2009-06-30", dailyweights = x, stde = TRUE)

ym_2 <- cal_2$rslt
eym_2 <- cal_2$erslt
yd_2 <- cal_2$days
eyd_2 <- cal_2$edays
```

## References

Bournay J., Laroque G. (1979). Reflexions sur la methode d’elaboration
des comptes trimestriels. *Annales de l’Insee, n°36, pp.3-30.*

Burden, R. L., Faires, J. D. (1997). Numerical Analysis (6th ed.).
*Brooks/Cole Publishing.*

Causey, B., and Trager, M.L. (1981). Derivation of Solution to the
Benchmarking Problem: Trend Revision. *Unpublished research notes, U.S.
Census Bureau, Washington D.C. Available as an appendix in Bozik and
Otto (1988).*

Chamberlin, G. (2010). Temporal disaggregation. *ONS Economic & Labour
Market Review*.

Di Fonzo, T., and Marini, M. (2011). A Newton’s Method for Benchmarking
Time Series according to a Growth Rates Preservation Principle. *IMF
WP/11/179*.

Daalmans, J., Di Fonzo, T., Mushkudiani, N., Bikker, R. (2018). Growth
Rates Preservation (GRP) temporal benchmarking: Drawbacks and
alternative solutions. *Survey Methodology, June 2018 Vol.44, No.1,
pp. 43-60 Statistics Canada, Catalogue No. 12-001-X*.

Dagum, E. B., and Cholette, P. A. (2006): Benchmarking, Temporal
Distribution and Reconciliation Methods of Time Series.
*Springer-Verlag, New York, Lecture notes in Statistics*.

Eurostat (2018). ESS guidelines on temporal disaggregation, benchmarking
and reconciliation. *2018 edition*.

Proietti, P. (2005). Temporal Disaggregation by State Space Methods:
Dynamic Regression Methods Revisited. *Working papers and Studies,
European Commission, ISSN 1725-4825*.

Quenneville, B., Fortier S., Chen Z.-G., Latendresse E. (2006). Recent
Developments in Benchmarking to Annual Totals in X12-ARIMA and at
Statistics Canada. *Statistics Canada, Working paper of the Time Series
Research and Analysis Centre*.

Quenneville, B., Picard F., Fortier S. (2012). Calendarization with
interpolating splines and state space models. *Statistics Canada, Appl.
Statistics (2013) 62, part 3, pp 371-399*.

Quilis, EM. (2018). Temporal disaggregation of economic time series -
The view from the trenches. *Statistica Neerlandica, Wiley*.

Santos Silva, J., Cardoso, F.N. (2001). The Chow-Lin method using
dynamic models. *Economic Modelling, 18 (2). pp. 269-280*.

Schafer, J., Strimmer, K. (2005). A Shrinkage Approach to Large-Scale
Covariance Matrix Estimation and Implications for Functional Genomics.
*Statistical Applications in Genetics and Molecular Biology, 4, 32.*.
