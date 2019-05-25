## The Kanoon Platform

**Objective**: To view the total count of cases as per Central Acts and Sections by aggregating data from [IndianKanoon](https://indiankanoon.org/)

**Motivation**:  It all started when we wanted to view the trends for cases listed under a particular act/section. IndianKanoon is a great resource to conduct quick research and it gives you advanced search capabilities to view judgements across geographies, but we wanted a quicker way to get aggregated numbers across all courts. This platform helps the user see these patterns across years and lets them export results in a convenient machine-readable format (csv/json)

**Packages**:  This tools stands on top of some amazing work done by developers, and we really appreciate them for opening up the source code. Kudos people :)
 * [shiny](https://shiny.rstudio.com/)
 * [shinyWidgets](https://github.com/dreamRs/shinyWidgets)
 * [shinyjs](https://github.com/daattali/shinyjs)
 * [DT](https://rstudio.github.io/DT/)
 * [shinycssloaders](https://github.com/andrewsali/shinycssloaders)
 * [rvest](https://blog.rstudio.com/2014/11/24/rvest-easy-web-scraping-with-r/)

The application was inspired a lot by the [Dreamr's shiny apps](http://shinyapps.dreamrs.fr/). The [Dreamr's team](https://twitter.com/dreamRs_fr) have contributed some useful stuff to the [rstats and shiny ecosystem](https://github.com/dreamRs) and we appreciate all their hard work. 

**Acknowledgments**: 
This package [and a lot of important research] was not possible without the work of [IndianKanoon](https://indiankanoon.org/).  We thank [Sushant Sinha](https://twitter.com/sushantsinha) and team for all their work on this irreplaceable platform. 

***
This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License](http://creativecommons.org/licenses/by-nc/4.0/)