# Prediction and Early Warning for the Increase in Risk of Contracting Lyme Disease in the United States

### Introduction and Project Statement
Growing up in the U.S. we would have heard of the dangers of ticks, and the multitude of diseases they carry.  Lyme disease is the most commonly heard one that occurs when a tick infected with Lyme disease bites and goes unnotices. For those infected, Lyme disease is a serious and potentially life long disease.


As a person who enjoys hiking and camping, however, in CA, there are 3 things we are constantly on the look out for: Poison Oak, Rattlesnacks, and ticks.  And with an increase in temp, and Lyme disease over the past 2.5-3 decades, I wanted to see trends and patterns and see if there is a way to educate and prevent the contraction of or reduce the chances of contracting Lyme disease.


Through research, I learned that ticks like heat and moisture, which led to the decision to gather/download data on average temperature and precipitation for the United States from the [NOAA](https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/statewide/time-series), and to gather/download Lyme disease data from the [CDC](https://wonder.cdc.gov/controller/datarequest/D130;jsessionid=3FF07DD71945682ED2C1FC449525), and then use those data to construct a data frame to use in a time-series model to create a prediction system with an informational/educational visualization.
___
### Table of Contents
##### What can be found in this Repo
* This README.md
* Data folder:
    * Folder containing subfolders for Lyme disease, weather, raw and processed data
    * Folder containing
        - final df used for modeling
        - models

* Code Folder:
    * [README](code/README.md) providing more detail about the data
    * Notebooks
        * [Notebooks 1](code/1_lyme_disease_data_prep_eda.ipynb): Lyme Disease Cases
        * [Notebooks 2](code/2-1_states_weather.ipynb): Weather
        * [Notebook 3](code/3_creating_df.ipynb): Creation of Modeling datset
        * [Notebook 4](code/4_seasonality_determination.ipynb): Determination of Seasonality
        * [Notebooks 5](code/5-1_modeling.ipynb): Modeling - 2 different cutoff dates
        * [Notebook 6](code/6_interpretation.ipynb): Interpretation
        * [Notebook 7](code/7_risk_mapping_early_warning.ipynb): Visualization

* Assests:
    All saved images
* Presentation in .pdf
___
### Workflow Steps & Techniques Used

- Data cleaning, preprocessing and EDA
    - Lot of creation of new data frames,
    - Implementing methods from os for files/folders
    - Joining techniques
- Creation of a final dataframe
    - Needing the index to be DateTimeIndex
    - Sorted by States
- Train-test-split (no StandardScaler on 70/30%)
- Checked seasonality to determine when and strength of patterns, trends, and seasonality
    - Seasonality during May-Aug
    - Seasonality strong over the years
- Set up Prediction
    - Will plot against actual to check accuracy for prediction
- Modeling
    - Seasonality
    - SimpleExpSmoothing Model
    - Holt-Winters Model
    - Autoregression Model
    - Random Forest (Tree-Based)
    - Gradient Boosting - XGBoost (Tree-Based)
    - SARIMA Model (multivariate) (time-series)
    - Prophet Model (time-series)
- Evaluation
    - Root Mean Squared Error (RMSE) — measures average magnitude of model errors (lower is better)
    - Mean Absolute Error (MAE) — average absolute difference between predicted and actual values (lower is better)
    - Mean Absolute Percentage Error (MAPE) — average percentage difference (lower is better)
    - R-squared (r2) — proportion of variance explained by the model (closer to 1 is better).
    - Precision	- For outbreak classification: proportion of predicted outbreaks that were correct (0–1)
    - Recall - For outbreak classification: proportion of actual outbreaks correctly identified (0–1)
    - Confusion_matrix - Classification results showing true/false positives and negatives for outbreak detection (threshold ≥ 2, per CDC).
- Interpretation & Conclusion
- Visualization using Plotly
    - Choropleth for metrics
    - Time Series Line Plot on final_df

---
### Notes 
Originally to reduce dimensionality, I was going to use the 9 regions from the CDC data and merge with the 9 regions from the NCEI.NOAA data.  Unfortunately, the regions from the 2 agencies were different.  Asides from the naming, there was little overlap in states and regions.  Since it was becoming more complicated to consolidate, I decided to go with just having 50 states, even though it was an increase in dimensionality because at least in joining the different datas, there was a "matching key

I also had more models originally planned, but due to time constraint, and what I felt not enough data, I reduced the number of models down to 7.  With more time, additional plotting that better visualized the nuances in the 3 different data would have been more insightful.

Since interactive visualization techniques are new, I didn't have enough time to explore all of them in detail.  For time-series data, like the CDC's Lyme disease, the following iare recommended:
* Plotly
  - can create brower-friendly plots and explore data dynamically
* Streamlit
    - Easy to build Python web app to explore dynamically 
* Tableau
    - Industry-standard tool for dashboards, and with minimal code 
And not all on 1 plot as that would be messy. I chose Plotly as it seemed really cool and I can do it in Jupyter Notebook.
___
### Results and Conclusion
With a train set from 2016-2020 (70%) and 2021-2022 (30%) the following models had the following accuracy:
| Model          | Average Classification Accuracy |
|:---------------|-------------------------------:|
| XGBoost        | 0.843537                       |
| RandomForest   | 0.834184                       |
| SARIMA         | 0.811224                       |
| Prophet        | 0.801020                       |
| Holt-Winters   | 0.797619                       |
| Autoregression | 0.784014                       |
| SES            | 0.770408                       |

While SES performed the worst for accuracy, it actually performed among the top 4 in the other evaluative metrics.  Therefore, the top 4 models are:
1) RandomForest
2) XGBoost
3) SES
4) SARIMAX

Even for using a train-test-split for 20% test data for just year 2022, after modeling and comparing said models for all 50 states based on different evaluative metrics, the top 4 models are:

1) SES/Prophet
2) XGBoost
3) RandomForest
4) SARIMAX
   
One possibility for the less than ideal accuracy and metrics performance could be because the CDC had changed the definition in 2022, and there was a drop in reported confirmed cases, which is a significant change from previous years. Using 2 yrs (30% in this case) for the test data set, contained some pattern from before yielded much better accuracy and evaluative metric scores.

Another possibility could be, had I used Total reported cases, the metrics could have performed better because the Total reported cases followed a trend more aligned with the previous years, despite the changes in definition from the CDC.

Some states had better accuracy than other, especially if they were states that routinely had Lyme disease cases reported.  The Eastern half of the U.S., specifically the NorthEast are hardest hit by Lyme disease cases, and when comparing each state to overall average can decrease accuracy and other metrics.  Perhaps with more time, more individual state focus would lead to better performing metrics.  Also, a focus on climate regions may better explain the lower accuracy.  Some states don't have much reported cases (either poor system of recording or just no cases).  Maybe the species of ticks carrying Lyme disease flourish elsewhere.

However, in terms of **prediction** and **risk mapping and early warning** the goal is to educate the populace and decrease instances of Lyme disease.  Using the classification recall on RandomForest, and calculating if more than half the cases were missed, and the result is a bit dismal -- 21 states failed to recognize an outbreak.

Which means, that while the models are "good", they are ***Not*** good enough for an early warning system, and probably more data is needed along with a broader definition of what to include in the data.  However, there's enough data to make broad, sweeping generalizations to warn the populace in *general*
___
### The Future
There is so much room to grow.  From processing data differently to include more cases to feature engineering regions, from graphing differently to tweaking models, which could all improve prediction.  For interactive visualization that could help with an early detection system, more exploration of availabe tools are waiting! 

Questions to be answered in the future:
* Is the time of year where cases increase, corresponding to increase in temp, the same all around the country, regardless of temperature threshold?
* What other factors influence increases in Lyme disease cases?  More people outdoors (track entry into parks?)? Some other factor encouraging tick population to increase so more bites?
* Why do some regions have more outbreaks? Specifically the NE corridor, Midwest, and mid-Atlantic?
