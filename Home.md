Welcome to the RP-Toolkit wiki!

This package is designated for Revealed Preference analysis.

If you have data of observations and prices per subject, you can use this package to easily calculate the number of WARP, GARP and SARP violations (and couples), to calculate the Afriat Efficiency Index, the Houtman-Maks Index and the Varian Efficiency Index.
This package implements novel algorithms for the calculation of the Houtman-Maks and Varian Indices, hence it calculates the Houtman-Maks precisely and fast, and in 99.9% it does so as well for the Varian Index.
(in extreme cases with very inconsistent subjects + more than a 100 observations, it will resort to an approximation, and will return lower and upper bounds for the Varian Index).
The package also allows to calculate residuals (In-sample and Out-of-Sample) for all implemented consistency indices.
In the future, we plan to add more indices (e.g. MPI, MCI).

You can also use this package to estimate the parameters of either 2 states disappointment aversion (with CRRA or CARA utility functions), or Other Regarding preferences (with CES utility function). The estimation is done by either NLLS (euclidean-based distance), MMI (utility-based distance) or BI (binary-based distance).
 This part of the package also allows to calculate the residuals according to each of the methods.
