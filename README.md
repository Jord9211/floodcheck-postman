# FloodCheck API v3.0: Postman Collection

Official Postman Collection (v2.1) and Environment template for **FloodCheck v3.0** (US FEMA flood zones, FIRM panels, LOMA/LOMR, LiMWA Coastal A, CBRA, CRS discounts, NHC SLOSH storm-surge depth, state evacuation zones, USGS elevation, FEMA NRI, OpenFEMA disaster history, and batch enrichment).

## Files

- `FloodCheck_v3.0.postman_collection.json`: Postman Collection v2.1 covering all v3.0 endpoints, `/v1/credits`, and `?format=geojson` examples.
- `FloodCheck_v3.0.postman_environment.json`: Environment template with direct `https://api.floodcheck.us` defaults plus optional RapidAPI and Direct Railway variables.

## Quick Start

1. Open Postman and click **Import**.
2. Import both `FloodCheck_v3.0.postman_collection.json` and `FloodCheck_v3.0.postman_environment.json`.
3. Select the **FloodCheck v3.0** environment in the top-right dropdown.

### Mode A: Direct FloodCheck API (Default, Prepaid Credits)

1. Get a non-expiring API key at `https://floodcheck.us/#developers`.
2. Keep `base_url` as `https://api.floodcheck.us`.
3. Set `X-API-Key` to your `fc_live_...` API key.

### Mode B: RapidAPI Gateway (Secondary)

1. Subscribe at `https://rapidapi.com/jord9211/api/floodcheck-api-v1-1`.
2. Set `base_url` to `https://floodcheck-api-v1-1.p.rapidapi.com`.
3. Disable `X-API-Key` and enable `X-RapidAPI-Key` + `X-RapidAPI-Host` in the environment and request headers.

### Mode C: Direct Railway Origin (Internal / Web App Secret)

1. Set `base_url` to `https://floodcheck-api-production.up.railway.app`.
2. Disable `X-API-Key`, `X-RapidAPI-Key`, and `X-RapidAPI-Host`, and enable `X-Web-App-Secret` with your `WEB_APP_SECRET` value.

## Included Endpoints

- **Health & Credits**
  - `GET /health`
  - `HEAD /health`
  - `GET /v1/credits`
- **Flood Zone**
  - `GET /v1/flood-zone` (JSON & GeoJSON)
  - `GET /v1/flood-zone/by-address` (JSON & GeoJSON)
- **Storm Surge & SLOSH Depth**
  - `GET /v1/storm-surge` (by coordinate, by address, & GeoJSON)
  - `GET /v1/surge-depth` (by coordinate + category, by address, & GeoJSON)
- **Risk Summary & Batch**
  - `GET /v1/risk-summary` (by coordinate, by address, & GeoJSON)
  - `POST /v1/risk-summary/batch` (JSON & GeoJSON FeatureCollection)
