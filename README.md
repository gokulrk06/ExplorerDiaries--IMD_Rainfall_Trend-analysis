# ExplorerDiaries:-IMD_Rainfall_Trend analysis 
The code base presents a beginer friendly trend analysis of IMD data 
# Kerala Rainfall Trend Analysis (IMD)

## Overview

This repository presents a comprehensive analysis of long-term rainfall trends over Kerala using gridded rainfall data from the India Meteorological Department (IMD). The study investigates both spatial and temporal variations in rainfall through statistical trend analysis and visualization.

## Objectives

- Analyze long-term rainfall variability over Kerala.
- Compute annual and monthly rainfall totals.
- Assess rainfall trends using the Mann–Kendall (MK) trend test.
- Estimate the magnitude of trends using Sen's slope estimator.
- Compare non-parametric trend analysis with ordinary least squares (OLS) linear regression.
- Produce publication-quality spatial and temporal visualizations.

## Dataset

- **Source:** India Meteorological Department (IMD)
- **Variable:** Daily Rainfall
- **Region:** Kerala, India
- **Period:** `2000 – 2020`

## Methodology

### Data Processing

- Loaded daily gridded rainfall data using **xarray**.
- Clipped the dataset to the Kerala boundary using **GeoPandas**.
- Computed:
  - Spatially averaged rainfall
  - Monthly rainfall totals
  - Annual rainfall totals

### Trend Analysis

#### Mann–Kendall Test

The Mann–Kendall (MK) test is a non-parametric statistical test used to determine whether a monotonic trend exists in a time series.

- Positive Z-value → Increasing trend
- Negative Z-value → Decreasing trend
- p-value < 0.05 → Statistically significant trend

#### Sen's Slope

Sen's slope estimator measures the magnitude of change.

- Positive slope → Increasing rainfall
- Negative slope → Decreasing rainfall

#### Linear Regression

Ordinary Least Squares (OLS) regression was also applied to visualize long-term rainfall changes.

Unlike MK and Sen's slope, linear regression is sensitive to outliers and assumes a linear relationship between rainfall and time.

## Results

The repository includes

- Annual rainfall analysis
- Monthly rainfall climatology
- Monthly rainfall trend plots
- Pixel-wise Mann–Kendall Z-value maps
- Pixel-wise Sen's slope maps
- Monthly trend tables
- Publication-quality figures

