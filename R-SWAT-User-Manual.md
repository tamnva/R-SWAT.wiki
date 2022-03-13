## 1. Launch R-SWAT interface
### First approach (recommend for the first time you use R-SWAT, only steps 6 is required for the next time you run R-SWAT)
- Step 1: Install **[R version > 4.1.1](https://cran.r-project.org/bin/windows/base/)** or newer version (If you use old version of R this **might NOT** work). 
- Step 2: Install **[R studio](https://www.rstudio.com/)**
- Step 3: [Click here](https://github.com/tamnva/SWATshiny/archive/refs/heads/master.zip) to download the whole code of this app.
- Step 4: Extract the downloaded file => Open RStudio
- Step 5: Open the file *./R/loadPackages.R* with RStudio and install all packages list in this file (take 5-10 minutes).
- Step 6: Open the file server.R or ui.R in R studio => then click the green button named *Run App*

### Second approach (not recommended for the first time using R-SWAT, only step 3 is required for the next time you run R-SWAT)
- Steps 1-2: identical to Steps 1-2 in the first approach. These steps are optional, required only if R and RStudio has not been installed
- Step 3: Open R (or RStudio) and run the following commands

```  # Load shiny package
    library(shiny)

    # Automatically download this R-SWAT app (code + data) to your local machine and run it
    runGitHub("SWATshiny", "tamnva")
```
### Third approach (not recommended for the first time using R-SWAT, only step 5 is required for the next time you run R-SWAT)
- Step 1-4: identical to Steps 1-2 in the first approach. These steps are optional, required only if R and RStudio has not been installed or R-SWAT has not been download to your local computer.
- Step 5: Open R and run the following commands
```  # Load shiny package
    library(shiny)

    # Automatically download this R-SWAT app (code + data) to your local machine and run it
    runApp("RSWAT_folder")
```

## 2. Introduction to R-SWAT interface
   Insert 

## 3. Illustrative examples
   All of the required data to reproduce these example are in [this folder](https://github.com/tamnva/SWATshiny/tree/master/data)
### 3. Parameter sensitivity with R-SWAT
- Problem description: Perform parameter sensitivity analysis for streamflow at the catchment outlet using 
- Step 1: General setting (as shown in the figure below)
- Step 2: Parameter sampling
- 
