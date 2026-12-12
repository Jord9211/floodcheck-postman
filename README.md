# FloodCheck API v3.0 — Postman Collection

Official Postman Collection (v2.1) and Environment template for **FloodCheck v3.0** (US FEMA flood zones, FIRM panels, LOMA/LOMR, LiMWA Coastal A, CBRA, CRS discounts, NHC SLOSH storm-surge depth, state evacuation zones, USGS elevation, FEMA NRI, OpenFEMA disaster history, and batch enrichment).

## Files

- `FloodCheck_v3.0.postman_collection.json` — Postman Collection v2.1 covering all v3.0 endpoints and `?format=geojson` examples.
- `FloodCheck_v3.0.postman_environment.json` — Environment template with RapidAPI defaults and optional Direct Railway auth variable.

## Quick Start

1. Open Postman and click **Import**.
2. Import both `FloodCheck_v3.0.postman_collection.json` and `FloodCheck_v3.0.postman_environment.json`.
3. Select the **FloodCheck v3.0** environment in the top-right dropdown.

### Mode A: RapidAPI Gateway (Default)

1. Subscribe at `https://rapidapi.com/jord9211/api/floodcheck-api-v1-1`.
2. In the **FloodCheck v3.0** environment, set `X-RapidAPI-Key` to your RapidAPI key.
3. Keep `base_url` as `https://floodcheck-api-v1-1.p.rapidapi.com` and `X-RapidAPI-Host` as `floodcheck-api-v1-1.p.rapidapi.com`.

### Mode B: Direct Railway Origin (Internal / Web App Secret)

1. Set `base_url` to `https://floodcheck-api-production.up.railway.app`.
2. Disable `X-RapidAPI-Key` and `X-RapidAPI-Host` in the environment (or leave them unset) and enable `X-Web-App-Secret` with your `WEB_APP_SECRET` value.
3. In the collection headers, enable `X-Web-App-Secret` on requests (or use the collection-level `X-Web-App-Secret` header).

## Included Endpoints

- **Health**
  - `GET /health`
  - `HEAD /health`
- **Flood Zone**
  - `GET /v1/flood-zone` (JSON & GeoJSON)
  - `GET /v1/flood-zone/by-address` (JSON & GeoJSON)
- **Storm Surge & SLOSH Depth**
  - `GET /v1/storm-surge` (by coordinate, by address, & GeoJSON)
  - `GET /v1/surge-depth` (by coordinate + category, by address, & GeoJSON)
- **Risk Summary & Batch**
  - `GET /v1/risk-summary` (by coordinate, by address, & GeoJSON)
  - `POST /v1/risk-summary/batch` (JSON & GeoJSON FeatureCollection)
