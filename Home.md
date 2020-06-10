Welcome to the Age-dependent-Reference-Intervals_Generator wiki!

```bash
library(shiny)
runApp("app.R")
```
This Shiny App is a generator to create age-dependent data from biomarkers. The generated data can be downloaded and can be used in [Age-dependent-Reference-Intervals](https://github.com/SandraKla/Age-dependent-Reference-Intervals), see also the [Wiki](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Data-from-Generator). 

Available are following distributions: Normal-Distribution (`NO`), Log-Normal-Distribution (`LOGNO`), Box-Cox Cole and Green Distribution (`BCCG`), Box-Cox t Distribution (`BCT`) and Box-Cox Power Exponential Distribution (`BCPE`). The parameters μ (Mean), σ (Variance), ν (Skewness) and τ (Kurtosis) are changing over the time with a linear or an exponentially function. The linear function is:  `y = m*x + b` and the exponentially `y = a*e^(x*b)`. 

Or data can be generated with given reference intervals, use for this the Template _Percentile_Table_Template.csv_. </p>

## Packages 

* DT: Version 0.11
* shiny: Version 1.4.0

## R-Version

R version 3.6.1 (Action of the Toes)

## Contact

Please contact the developer under the Email-adress: _sandrakla97@web.de_, if you have any questions or problems.

## References

Zierk J, Hirschmann J, Toddenroth D, et al. Next-generation reference intervals for pediatric hematology. Clin Chem Lab Med. 2019;57(10):1595‐1607. [10.1515/cclm-2018-1236](https://doi.org/10.1515/cclm-2018-1236)

Zierk J, Arzideh F, Rechenauer T, et al. Age- and sex-specific dynamics in 22 hematologic and biochemical analytes from birth to adolescence. Clin Chem. 2015;61(7):964‐973. [10.1373/clinchem.2015.239731](https://doi.org/10.1373/clinchem.2015.239731)