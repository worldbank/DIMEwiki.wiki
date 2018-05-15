# Pre-publication code review

When you submit a working paper for internal review, DIME Analytics will support review and release of the reproduction data and code via the [World Bank GitHub](https://github.com/worldbank). The goal is to ensure that working papers by DIME are fully reproducible. To complete this review, please submit the following to [DIME Analytics](mailto:dimeanalytics_internal_use_only@worldbank.org) alongside the submission of the working paper to the peer review process (currently organized by Dan Rogger):

1. The working paper submission, including tables and figures
1. The directory that reproduces the results exactly, including:
    1. The master do-file
    1. All dofiles required to produce results
    1. The data required to produce the results
    1. The TeX file that compiles the tables and figures if applicable (otherwise, the order of the tables and figures should be obvious from the way they are named and organized)

DIME Analytics will edit *only* the top-level directory global in the master do-file and run it to reproduce the results. We will return a list of errors if any occur, as well as general suggestions for code improvements and places where existing programs can save time and effort for your future work.

Then, we will organize a public release repository on GitHub ([such as this example](https://github.com/worldbank/Water-When-It-Counts)). This will contain all the files needed to reproduce the results, including a version of the datasets you provide, stripped to contain only the variables needed for analysis (using [saveopendata](https://github.com/worldbank/stata/blob/6dd3d5dfb62b2fb95dd4ab57598b8de75298da75/dev/openstatakit/saveopendata.ado)). *Please let us know if any other data may not be publicly released so we can remove the appropriate materials from the repository!* We will share a private repository with you once it is created, and make it public once the working paper is released.