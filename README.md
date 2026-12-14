# Climate Data Analysis and Forecasting in Egypt

This project was developed as a team capstone for the Digital Egypt Pioneers Initiative (DEPI). Our goal was to use historical climate data to understand how climate conditions vary across Egypt and explore their applications in agriculture and renewable energy.

The project has three main parts: collecting and preparing the climate data, forecasting climate variables using LSTM, and grouping geographic areas using K-Means clustering.

## Data

The project documentation describes five years of daily historical data and 48 climate features collected from the NASA POWER API. These include temperature, solar radiation, wind, precipitation and soil conditions. Additional geographic data comes from Open Elevation, Natural Earth, OpenStreetMap and FAO.

## Methodology

### 1. Data collection and preprocessing

We collected climate data, cleaned the datasets and prepared temporal and geographic features for analysis. The exploratory analysis examines how climate variables change across seasons and locations.

### 2. Climate forecasting

The LSTM experiments explore time series forecasting of climate variables. The notebooks and exported predictions are in [LSTM Model/](LSTM%20Model/).

![Climate forecasting results](src/LSTM2.png)

### 3. Geographic clustering

We used K-Means to group areas with similar climate conditions and explored crop compatibility for different seasons. The clustering notebooks and supporting geographic data are in [Clustering/](Clustering/).

![Agricultural clusters](src/Agricluster1.png)

### 4. Visualization

Five dashboards were developed for temperature, solar radiation, wind, rainfall and soil conditions.

<details>
<summary>View dashboards</summary>

![Temperature](src/Dash1.png)
![Solar radiation](src/Dash2.png)
![Wind](src/Dash3.png)
![Rainfall](src/Dash4.png)
![Soil](src/Dash5.png)

</details>

The Streamlit application brings together geographic visualization, LSTM predictions and agricultural clustering.

![Streamlit application](src/Streamlit1.png)

## Repository structure

- [LSTM Model/](LSTM%20Model/): forecasting notebooks and predictions.
- [Clustering/](Clustering/): geographic clustering and crop compatibility.
- [Dashboard/](Dashboard/): dashboards.
- [StreamlitPage/](StreamlitPage/): interactive application.
- [data/](data/): datasets and compressed data files.
- [Reports/](Reports/): project reports.
- [Presentation/](Presentation/): project presentation.

## Running the application

Clone the repository and install the dependencies:

```bash
git clone https://github.com/ahmedlapip/DEPI_DATA.git
cd DEPI_DATA
pip install -r requirements.txt
```

Extract `data/Applications.zip` so that `data/Applications.csv` is available, and extract any other required datasets.

```bash
streamlit run StreamlitPage/application.py
```

The current application uses a Windows-style path for one of its datasets; this may need to be adjusted on Linux or macOS.

## Limitations

The clustering model mainly uses climate and geographic features. Crop recommendations do not fully account for water availability, soil nutrients, market demand or other socioeconomic factors. They should be treated as exploratory findings rather than agricultural advice.

## Data sources

- [NASA POWER API](https://power.larc.nasa.gov/docs/)
- [Open Elevation](https://open-elevation.com/)
- [Natural Earth](https://www.naturalearthdata.com/)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [FAO](https://www.fao.org/faostat/en/#data)

## Team

- Ahmed Ashraf Labib
- Abdullah Saleh Mahmoud
- Mariam Ehab Mostafa
- Mohamed Ragab Attia
- Sara Ahmed Omar Ali
- Mohamed Sameh Abozaid

This project was completed as part of the Digital Egypt Pioneers Initiative, an initiative of the Ministry of Communications and Information Technology in Egypt, with support from CLS (Creative Learning Solutions) and our instructor, Dr. Alaa Abdel-Moaty.
