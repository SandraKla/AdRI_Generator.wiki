**Welcome to the Age-dependent-Reference-Intervals Generator Wiki!**
<img src="https://github.com/SandraKla/Age-dependent-Reference-Intervals_Generator/blob/master/www/Logo.svg" width="225px" height="150px" align="right"/>

This Shiny App is a generator to create age-dependent data from different analytes. The generated data can be downloaded and can be used in the Shiny App [Age-dependent-Reference-Intervals](https://github.com/SandraKla/Age-dependent-Reference-Intervals), see also the [Wiki](https://github.com/SandraKla/Age-dependent-Reference-Intervals/wiki/Data-from-Generator). 

Available are following distributions: Normal-Distribution (`NO`), Log-Normal-Distribution (`LOGNO`), Box-Cox Cole and Green Distribution (`BCCG`), Box-Cox t Distribution (`BCT`) and Box-Cox Power Exponential Distribution (`BCPE`). The parameters μ (Mean), σ (Variance), ν (Skewness) and τ (Kurtosis) are changing over the time with a linear or an exponential function. The linear function is:  `y = m*x + b` and the exponentially `y = a*e^(x*b)`. 

Negative values are deleted automatically. The generator determines that "Generator" is saved as the station and that all values ​​are unique and have none gender. To add ill patient and factor can be added to μ (only by Normal-Distribution) and a percentage for pathological cases.

Normally distributed data can be generated with given reference intervals (data for the reference intervals must be from normally distributed analytes!), use for this the Template: _Percentile_Table_Template.csv_. The used formula to calculate µ and σ is: `(Q97.5 - Q2.5)/σ = (pnorm(97.5)-pnorm(2.5))/1` and `µ <-RI +- 1.96*σ`.

## Versions 

* [R](https://www.r-project.org): Version 3.6.1 (_Action of the Toes_)
* [DT](https://cran.r-project.org/web/packages/DT/index.html): Version 0.11
* [shiny](https://cran.r-project.org/web/packages/shiny/index.html): Version 1.4.0
* [gamlss](https://cran.r-project.org/web/packages/gamlss/index.html): Version 5.1-6  

## Contact

Please contact the developer under the Email-adress: _sandrakla97@web.de_, if you have any questions or problems.

## References

Zierk J, Hirschmann J, Toddenroth D, et al. Next-generation reference intervals for pediatric hematology. Clin Chem Lab Med. 2019;57(10):1595‐1607. [10.1515/cclm-2018-1236](https://doi.org/10.1515/cclm-2018-1236)

Zierk J, Arzideh F, Rechenauer T, et al. Age- and sex-specific dynamics in 22 hematologic and biochemical analytes from birth to adolescence. Clin Chem. 2015;61(7):964‐973. [10.1373/clinchem.2015.239731](https://doi.org/10.1373/clinchem.2015.239731)

Hoffmann, G., Klawonn, F., Lichtinghagen, R., & Orth, M. (2017). Der zlog-Wert als Basis für die Standardisierung von Laborwerten, Journal of Laboratory Medicine, 41(1), 23-32. [https://doi.org/10.1515/labmed-2016-0087](https://doi.org/10.1515/labmed-2016-0087)