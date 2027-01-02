# infoxtr

<!-- badges: start -->

[![CRAN](https://www.r-pkg.org/badges/version/infoxtr)](https://CRAN.R-project.org/package=infoxtr)
[![CRAN Release](https://www.r-pkg.org/badges/last-release/infoxtr)](https://CRAN.R-project.org/package=infoxtr)
[![CRAN Checks](https://badges.cranchecks.info/worst/infoxtr.svg)](https://cran.r-project.org/web/checks/check_results_infoxtr.html)
[![Downloads_all](https://badgen.net/cran/dt/infoxtr?color=orange)](https://CRAN.R-project.org/package=infoxtr)
[![Downloads_month](https://cranlogs.r-pkg.org/badges/infoxtr)](https://CRAN.R-project.org/package=infoxtr)
[![License](https://img.shields.io/badge/license-GPL--3-brightgreen.svg?style=flat)](http://www.gnu.org/licenses/gpl-3.0.html)
[![Lifecycle: experimental](https://lifecycle.r-lib.org/articles/figures/lifecycle-experimental.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)
[![R-CMD-check](https://github.com/stscl/infoxtr/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/stscl/infoxtr/actions/workflows/R-CMD-check.yaml)
[![R-universe](https://stscl.r-universe.dev/badges/infoxtr?color=cyan)](https://stscl.r-universe.dev/infoxtr)

<!-- badges: end -->

<a href="https://stscl.github.io/infoxtr/"><img src="man/figures/infoxtr.png" align="right" hspace="5" vspace="0" width="15%" alt="infoxtr website: https://stscl.github.io/infoxtr/"/></a>

***Information**-Theoretic Measures for Revealing Variable **Interactions***

*infoxtr* is an R package for analyzing variable interactions using information-theoretic measures. It supports both pairwise and higher-order interaction analysis across temporal and spatial observations. Powered by a pure C++ engine with a lightweight R interface, the package also exposes its headers for direct integration into other R packages.

> *Refer to the package documentation <https://stscl.github.io/infoxtr/> for more detailed information.*

## Installation

- Install from [CRAN](https://CRAN.R-project.org/package=infoxtr) with:

``` r
install.packages("infoxtr", dependencies = TRUE)
```

- Install binary version from [R-universe](https://stscl.r-universe.dev/infoxtr) with:

``` r
install.packages("infoxtr",
                 repos = c("https://stscl.r-universe.dev",
                           "https://cloud.r-project.org"),
                 dependencies = TRUE)
```

- Install from source code on [GitHub](https://github.com/stscl/infoxtr) with:

``` r
if (!requireNamespace("pak", quietly = TRUE)) {
    install.packages("pak")
}
pak::pak("stscl/infoxtr", dependencies = TRUE)
```

## References

Schreiber, T., 2000. Measuring Information Transfer. Physical Review Letters 85, 461–464. [https://doi.org/10.1103/physrevlett.85.461][1].

Kraskov, A., Stogbauer, H., Grassberger, P., 2004. Estimating mutual information. Physical Review E 69. [https://doi.org/10.1103/physreve.69.066138][2].

Glielmo, A., Zeni, C., Cheng, B., Csanyi, G., Laio, A., 2022. Ranking the information content of distance measures. PNAS Nexus 1. [https://doi.org/10.1093/pnasnexus/pgac039][3].

Del Tatto, V., Fortunato, G., Bueti, D., Laio, A., 2024. Robust inference of causality in high-dimensional dynamical processes from the Information Imbalance of distance ranks. Proceedings of the National Academy of Sciences 121. [https://doi.org/10.1073/pnas.2317256121][4].

Martinez-Sanchez, A., Arranz, G., Lozano-Duran, A., 2024. Decomposing causality into its synergistic, unique, and redundant components. Nature Communications 15. [https://doi.org/10.1038/s41467-024-53373-4][5].

Zhang, X., Chen, L., 2025. Quantifying interventional causality by knockoff operation. Science Advances 11. [https://doi.org/10.1126/sciadv.adu6464][6].

&nbsp;

[1]: https://doi.org/10.1103/physrevlett.85.461
[2]: https://doi.org/10.1103/physreve.69.066138
[3]: https://doi.org/10.1093/pnasnexus/pgac039
[4]: https://doi.org/10.1073/pnas.2317256121
[5]: https://doi.org/10.1038/s41467-024-53373-4
[6]: https://doi.org/10.1126/sciadv.adu6464
