# Bangalore House Price Prediction

A simple Flask web app and REST API that predicts Bangalore house prices using a trained Linear Regression model.

## Project Structure
- `server/` — Flask app, templates, static assets, API, and model loader
  - `server/server.py` — Flask entry point (WSGI app object: `app`)
  - `server/util.py` — Loads artifacts and performs prediction
  - `server/artifacts/` — Model files: `columns.json`, `banglore_home_prices_model.pickle`
  - `server/templates/` — HTML templates (UI)
  - `server/static/` — JS/CSS assets
- `model/` — Notebook, dataset, and original artifacts

## Local Setup
1) Ensure Python 3.10+ is installed.
2) Create and activate a virtual environment in `server`:
   ```bash
   cd server
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3) Run the app locally:
   ```bash
   python server.py
   # App runs at http://127.0.0.1:5000/
   ```

## API Endpoints
- `GET /get_location_names` — Returns available locations
- `POST /predict_home_price` — JSON body:
  ```json
  {
    "total_sqft": 1200,
    "bhk": 2,
    "bath": 2,
    "location": "1st Phase JP Nagar"
  }
  ```
  Response:
  ```json
  { "estimated_price": 187.2 }
  ```

## Deployment to Render
This app is ready to deploy on Render.

- Root Directory: `server`
- Build Command: `pip install -r requirements.txt`
- Start Command (Gunicorn): `gunicorn server:app --bind 0.0.0.0:$PORT`

Notes:
- `server/util.py` loads artifacts via relative paths under `server/artifacts/`, which is compatible when Root Directory is `server`.
- `requirements.txt` includes `gunicorn` for production WSGI serving.

## License
MIT (or your preferred license).