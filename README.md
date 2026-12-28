# PRISM-Climate-API
This PRISM Climate API is an open source Python tool for downloading, processing, and analyzing PRISM Climate Group data repositories. `PRISM-Climate-API` implements published methods for calculating a Normalized Antecedent Precipitation Index (NAPI) and Effective Precipitation (Peff). This application also incorporates Python libraries that enable mapping functionality to define geographic areas of interest and generate new rasters for display and further analysis within geospatial environments. Other built-in functions automate the creation of a logical directory structure, calculation of exploratory statistics, and generation of a CSV spreadsheet to house analysis results. 

Precipitation data is available via the current version of the application. More climate variables and functions to analyze those variables will be made available as the application continues to be developed. 

## Table of Contents
- [PRISM Climate Group](#prism-climate-group)
- [Installation & Dependencies](#installation-&-dependencies)
- [Using the API](#using-the-api)
  - [Configuration](#configuration)
  - [Application Data](#application-data)
  - [Key Features](#key-features)
  - [Supported Indices](#supported-indices)
- [Documentation](#documentation)

## PRISM Climate Group
Developed through Oregon State University, the PRISM Climate Group gathers and centralizes climate measurements from various monitoring networks and integrates them into high-resolution, gridded raster datasets. These data gathering systems collect real-time and recorded weather observations from tens of thousands of reporting climate stations managed by over 50 different public and private groups around the United States. The Group then applies high-performance computing and a variety of modeling techniques to perform sophisticated quality control at several spatial and temporal resolutions. Downloaded grids are delivered in Cloud Optimized GeoTIFF (COG) format. PRISM time series data covers daily (1981-present), monthly (1895-present), and annual (1895-present) temporal periods. A spatial resolution of 800m is available through the application.

Automated data download is facilitated through PRISM's web services which enable direct HTTP Get requests for PRISM grids. See the [PRISM web services documentation](https://prism.oregonstate.edu/downloads/) for more information. 

## Installation & Dependencies
To install `PRISM-Climate-API`, a working version of Python has to be locally installed on the user's computer. Using [uv](https://docs.astral.sh/uv/) can be useful to aid in managing Python and application dependencies, but users are free to use any preferred Python installation method. 

To get the latest version:
```
pip install PRISM-Climate-API
```
Or with uv:
```
uv pip install PRISM-Climate-API
```
To update, use:
```
pip install PRISM-Climate-API --upgrade
```

`PRISM-Climate-API` depends on a number of Python packages, of which all are automatically install when using pip install manager. To know which dependencies exist, check the `pyproject.toml` or `requirements.txt` file. 

## Using the API
The PRISM Climate Group web services allows users to freely query public datasets via direct HTTP GET requests to the `services.nacse.org` endpoints without authentication. While no key or token is required, the service limits how frequently a user can download the exact same file (typically restricting repeated requests for the same dataset within a 24-hour window) and expects polite request spacing for bulk downloads.

URL endpoints follow a defined schema for data access:
```
https://services.nacse.org/prism/data/get/<region>/<resolution>/<element>/<date>
```
See the [PRISM web services documentation](https://prism.oregonstate.edu/downloads/) for more information.

### Configuration
The PRISM Climate API package includes a configuration script (`config.py`) that allows users to pre-configure the application workflow and runtime parameters. The application can operate completely from configuration toggles, interactive terminal configuration, or a combination of both. Application configuration allows the user to control the specific functionality needed to process each request. 

### Application Data
The application package includes an `app_data` folder, with sub-folders, that houses the geospatial data necessary for localized analysis. TIFF rasters for hydrologic soil groups (`hydrologic_soil_groups`) and national land cover (`nlcd_lndcov`) are provided and are required to calculate NAPI and Peff. This folder should also be used to store shapefiles needed to clip data geometry to a defined area of interest (`regional_aoi`).

### Key Features
This application features a defined workflow designed to automate the entire data processing pipeline from initial request to final output. Upon receiving a user request, the API executes a series of actions, including:

- Establish a connection between the user's request and the PRISM data source
- Download the requested climate data time series directly from the PRISM server
- Automate the extraction of data files from downloaded zipped folders
- Organize and sort data files into a logical directory structure
- Clip raster data to a user defined geographic area of interest
- Calculate key statistics from the processed rasters
- Calculate NAPI using the methodology introduced by Heggen 2001
- Calculate Peff using NAPI and the Natural Resources Conservation Service Curve Number (NRCS-CN) methodology
- Save all calculations to a CSV spreadsheet
- Return the requested dataset to the user in a clean, processed format suitable for immediate analysis and visualization
  
### Supported Indices
| Variable | Index | Description | Documentation |
| :--- | :--- | :--- | :--- |
| Precipitation | `NAPI` | Computes a continuous, dimensionless moisture index normalized against station mean precipitation and antecedent window length | [Heggen 2001](https://doi.org/10.1061/(ASCE)1084-0699(2001)6:5(377)) |
| Precipitation | `NRCS-CN` | Estimates direct rainfall runoff depth from total rainfall using a dimensionless basin parameter driven by soil group, land cover, and antecedent moisture | [National Engineering Handbook 2021](https://directives.sc.egov.usda.gov/directive/24): Chapter 2, Part 650 |

## Documentation
Official, technical, documentation is coming soon
