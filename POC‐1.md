## Data handling

* Use `timetable` objects to carry input and output data around
* Use `datetime` objects to time-stamp observation periods with fixed conventions for representing lower-frequency dates (e.g. the first day of the first month in a given period)
* Create convenience functions (creating periods of different frequencies, reading/writing timetables, extracting/storing data from/to timetables)

## VAR descriptor (meta information)

* Names of endogenous
* Names of exogenous
* Order (lags)

## Data composer

* Factors
* Dummies
* Given a VAR descriptor and a timetable, create various forms of input data (endogenous, exogenous, pure-data RHS, augmented RHS, etc.)

## Reduced-form estimator

* Technique-specific settings
* Given LHS and RHS data, `drawFromPosterior` return a number of draws (`beta`, `Sigma`) from the posterior distibution

## Estimated reduced-form VAR model

* Stores draws  from the posterior
* Given data

## Structural identifier

* Technique-specific settings
* Given `Sigma`, return identification matrix `D`

## Identified structural VAR model

* Stores (`beta`, `Sigma`, `D`, ...)
* Given data, performs modeling tasks: IRFs, forecasts, conditional forecast, decompositions...

## Conditional forecast plan

* Meta information about conditioning






