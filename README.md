# Matsya Flood Detector

Local flood-risk dashboard with a Flask API backend and a static HTML/JS frontend.

## Quick start (local API + dashboard)

1. Create and activate a virtual environment, then install the minimal API dependencies:

```
cd c:\Users\Gyanav\Downloads\Matsya-Flood-detector-main\Matsya-Flood-detector-main
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install Flask Flask-Cors pandas
```

2. Start the backend API:

```
cd backend
python app.py
```

3. Point the frontend to your local API by editing `frontend\config.js`:

```
API: {
  BASE_URL: 'http://localhost:5000',
  ...
}
```

4. Serve the frontend (static files):

```
cd ..\frontend
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Optional: refresh data by running the model pipeline

This regenerates CSVs and the map used by the API. It requires extra dependencies and API credentials.

1. Install additional dependencies:

```
pip install PyYAML scikit-learn statsmodels matplotlib seaborn geopandas rasterio folium rtree requests numpy joblib xarray netCDF4 cfgrib cdsapi tqdm
```

2. Run the full pipeline:

```
cd backend
python run_model.py
```

### Credentials

1. **WeatherAPI**: Update the `API_KEY` in:
   - `backend\csv_generator\generator.py`
   - `backend\csv_generator\combine_generator.py`
2. **CDS API (ERA5)**: `backend\flood_detector\download_era5_upstream.py` uses `cdsapi`. Configure your `~\.cdsapirc` file per the CDS API docs.

### Alternative trigger

With the backend running, you can also trigger the pipeline via:

```
POST http://localhost:5000/api/run-models
```
