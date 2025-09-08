# Quick Summary of Notebooks
There are 6 main notebooks covering cleaning, preprocessing, EdA, modeling, and visualization.
Raw data includes Lyme disease cases from the [CDC](https://wonder.cdc.gov/controller/datarequest/D130;jsessionid=3FF07DD71945682ED2C1FC449525) and weather for each state from [ncei.noaa.gov](https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/statewide/time-series)

### Notebooks 1: Lyme Disease Cases
Completing the Cleaning, Preprocessing, and EDA through just these 6 datasets, I have determined the following:

1) Lyme Disease cases have risen over the years since 1996
2) There appears to be seasonality (during the months of May-Aug) in the whole of the U.S.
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

Each sub-notebook 2 has 10 states in alphabetical order to prevent excessive scrolling

**Quick Observation:** Temperatures since 1992 on average has risen for all states by <10˚F and we know from the [CDC](https://www.cdc.gov/climate-health/media/pdfs/vector-borne-disease-final_508_1.pdf) that heat increases the population of ticks.

### Notebook 3: Creation of Modeling datset
Combined the final Lyme disease dataset with Weather dataset for the 50 states to create a new dataset that has Year-Month-Last day as the index and columns of state, Lyme disease confirmed cases, avg temp, and avg precipitation.

It was important to have it in a particular layout, primarily sorted by date, in order to make time-series modeling easier and prevent data leakage since a cutoff date would be needed for the train-test split.

Combining multiple dataframes with only the date index being the common "column" required many steps, including extracting state name from the weather data, applying it to the specific weather data, marging the state weather onto the Lyme disease dataset, and cleaning up and sorting again.

### Notebook 4: Determination of Seasonality
Preliminary Seasonality for the entire U.S. was determined from 2 of the datasets using ACF and PACF. During the months of May-Aug we can see the increase in Lyme disease cases reported.

### Notebook 5: Modeling
The following models were used: 

1) Seasonality
4) SimpleExpSmoothing Model (moving avg)
5) Holt-Winters Model
6) Autoregression Model 
   **Tree-Based **
8) Random Forest
9) Gradient Boosting (XGBoost)
   **time-series **
11) SARIMA model (multivariate)
12) FB Prophet Model

### Conclusion
**No one model** was *the* best, but the top 4 were 
- SES,
- Random Forest,
- XGBoost, and
- SARIMA.

This could be attributed to the fact that I only used confirmed cases and the pattern changed in 2022.

### Notebook 6: Intrepretation and Conclusion
Covers slightly more than what is covered here

### Notebook 7: Visualize with Plotly for Risk Mapping
Introductory visualization through Plotly of the datasets.  For future growth, I would love to explore how to incorporate more data not only into Plotly, but to explore visualization through Streamlit and Tableau.  Creating a web app interface that is automatically or at least periodically updated with newer data would be not only cool but extremely educational.

Belatedly (as in at the end), I learned that the [CDC](https://www.cdc.gov/ticks/data-research/facts-stats/index.html) has very cool visualizations as well.
