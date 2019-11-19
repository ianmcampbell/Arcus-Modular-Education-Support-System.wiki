## PackageManagement Provides 2 Main Functions

1. Identify which packages are currently installed on the server
2. Install new packages

## Review Installed Packages
When starting the app, the number of installed packages are listed. Press the Review button to see the list of all installed packages and their versions. This is the output of `installed.packages()`.

## Install New Package

1. To install a new package type the name of the package in the box and press the Search button. Note that R packages are case sensitive. No quotation marks are required. 
2. The app matches your search query against the output of `available.packages()`. If a match is found, you are presented with the option to install that package. 
3. Press the Install Package to Server button to run `install.packages`. The output of `stdout` and `stderr` are printed for you to assess the success after the attempt is completed. 
