# Quick Summary of Notebooks
There are 6 main notebooks covering cleaning, preprocessing, eda, modeling, and visualization.
Data includes Lyme disease cases from the [CDC](https://wonder.cdc.gov/controller/datarequest/D130;jsessionid=3FF07DD71945682ED2C1FC449525) to weather for each state from [ncei.noaa.gov](https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/statewide/time-series)

### Notebooks 1: Lyme Disease Cases
Completing the Cleaning, Preprocessing, and EDA through just these 6 datasets, I have determined the following:

1) Lyme Disease cases have risen over the years since 1996
2) There appears to be seasonality (during the months of May-Aug) that'll be explored
3) Confirmed cases values will be used because CDC has changed the definition of what is a probable case many times, while the definition of confirmed cases as remained consistent.
4) An avg ratio or weight of every month from 2016-2022
5) Data will be used from years 2016-2022 (7 yrs), as those are the years CDC has available for download for states on a yearly basis.  We'll be losing about 17 yrs of data from 1996, but at least we were able to determine patterns and trends and that there is something here.
6) The final index will be in datatime format with last day of month because:
    * many ML libraries and time series methods are designed to work best with a continious datetime index,
    * the format simplifies time-based operations such as resampling, lagging, and rolling windows,
    * time features can be easily extracted as separate columns if I need them.
    --> Basically, modeling pipeline will be easier

### Notebooks 2: Weather
Created new dataframes of all states as rows while the index is year-month, and the columns are 'Avg Temp' and 'Avg Precipitation' by creating a function to 
* take in the 2 datasets,
* preprocess them,
* merge the 2 into 1 datasframe and
* plot the result.

Each Notebook 2- has 10 states in alphabetical order

### Notebook 3: Creation of Modeling datset
Combined Lyme disease dataset 6 with Weather dataset _ to create a new dataset that has Year-Month-Last day as the index and columns of state, Lyme disease confirmed cases, avg temp, and avg precipitation

### Notebook 4: Determination of Seasonality
Preliminary Seasonality was determined from 2 of the datasets

### Notebook 5: Modeling
The following models were used: 

1) Null Baseline: Naive Forecast
2) Null Baseline: Simple Avg of training data
3) Null Baseline: Seasonality (maybe notebook #3)
4) SimpleExpSmoothing Model (moving avg)
5) Holt-Winters Model
6) Autoregression Model - Linear Model
   **Tree-Based **
8) Random Forest
9) Gradient Boosting (XGBoost, LightGBM, CatBoost)
   **time-series **
10) ARIMA model (just LD) 
11) SARIMA model (multivariate)
12) FB Prophet Model
13) VAR Model

Conclusion:
The best model was __ with accuracy of ___ and ___

### Notebook 6: Risk Mapping and Early Warning
