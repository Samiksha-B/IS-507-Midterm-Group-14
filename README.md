# IS 507 Midterm – Group 14
## Predicting Chicago 311 Service Requests After Winter Storms

**Team:** Samiksha Sunil Bhor, Rutvika Ahire, Ryan Kelly

### Overview
Chicago winters bring heavy snow, ice, and extreme cold. These conditions damage roads and water utilities and cause spikes in 311 service requests, which strain city resources and slow response times. This project builds a model to predict daily 311 requests for each of Chicago's 50 wards after winter weather events, so city officials can plan resources ahead of time.

### Research Questions
1. How does winter weather affect Chicago's roadway and utility infrastructure across wards?
2. How do winter weather events affect the number of 311 requests, and how long after a storm do requests start to rise?
3. Does a weather-based prediction model forecast requests more accurately than simple baselines?

### Data Sources
- **Chicago 311 Service Requests** (Chicago Data Portal): about 14.8M rows, Dec 2018 to present
- **NOAA GHCN-Daily**, Chicago O'Hare station (USW00094846): snowfall, snow depth, temperature, wind speed
- **Ward demographics** (census data, optional)

### Methodology
- **Unit of analysis:** one ward on one day; target = number of requests
- **Features:** daily weather, lagged weather (1, 2, 3, 5, 7 days), forecast weather, freeze-thaw flag, calendar variables, past 7-day request counts, ward ID
- **Models:** LightGBM (main model) and Random Forest, both with Poisson loss for count data
- **Validation:** time-based split (train on earlier winters, test on winter 2025–26) with rolling cross-validation
- **Metrics:** MAE, RMSE, Poisson deviance, surge-day MAE, and top-10 busiest ward accuracy


### Repository Contents
- `Train_pred.ipynb`: data cleaning, baselines, and modeling

