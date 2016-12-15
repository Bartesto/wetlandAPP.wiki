## Welcome to the wetlandAPP wiki!

This app has been developed to explore the potential of Shiny to aid in visualising water depth models and as a way of distributing modeled data. This initial trial app models water depth in a subset of the SWWMP sites that are located in USGS Landsat path/rows 111/082 and 111/083 using the archive of satellite imagery and depths taken from the field. 

## The Process So Far...
* SWWMP sites were obtained from the Wetland branch. 
* Shape files were created that captured the extent of each wetland. 
* These shape files were then used to extract the mean Landsat shortwave infrared band from the archive of imagery held by the RSSA section. During the extraction process imagery was QA'd for cloud.
* The app then:
    * Matches depth measurements from the field to satellite data within a user specified allowable day range.
    * Further filters the data with a user specified allowable error margin for field depth measurements.
    * Models the relationship using a linear log model or linear.
    * Sketches the model fit.
    * Provides a summary table for the model so that you can see the effect of changing variables.
    * Sketches the predicted depths for the wetland using all suitable archived Landsat data.
    * Allows for the download of all plots and data used for the predictions.

## So To Run This App...
To run this app open a session of R and run the following code:

    library(shiny)
    runGitHub("wetlandAPP", "Bartesto")

You may need to download and install the "shiny" package from CRAN. All other required packages will be downloaded and installed when the app is run. The complete list of packages is, "shiny", "broom", "dplyr", "ggplot2".
