# Seoul Bike Rentals: Regression

Built with guidance from the [Machine Learning course](https://www.youtube.com/watch?v=i_LwzRVP7bg) by Kylie Ying and freeCodeCamp.org.

---
## Dataset

The dataset was retrieved from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Seoul+Bike+Sharing+Demand). It contains weather information (Temperature, Humidity, Windspeed, Visibility, Dewpoint, Solar radiation, Snowfall, Rainfall), the number of bikes rented per hour and date information.

Bike-sharing systems face a core supply challenge: bikes need to be available at the right stations at the right time. Being able to predict rental demand from environmental conditions helps city operators maintain a stable and accessible supply throughout the day, so I analyzed their availability at noon with disregard to some classes that seemed to have no correlation to the data when isolated for simplification and noise cutting.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook main.ipynb
```
