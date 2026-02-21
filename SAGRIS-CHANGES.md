# SAGRIS ODC STAC Browser — Changes

**Base version:** stac-browser v5.0.0-beta.1 (commit `8a16d7d3`)  
**Deployment:** https://odcube.landimage.info/browser/  
**Maintained by:** Geomatrix UAB (SAGRIS project)  
**Last updated:** 2026-02-21

---

## Overview

This repository is a fork of [radiantearth/stac-browser](https://github.com/radiantearth/stac-browser)
adapted for deployment with [Open Data Cube](https://www.opendatacube.org/) (ODC) Explorer's
STAC API. The SAGRIS Sentinel-1 Data Cube contains approximately 850,000 SAR datasets
covering Europe (2015–2026), served via ODC Explorer with a STAC-compliant API.

During deployment against ODC Explorer's STAC API, several compatibility issues were
identified in v5.0.0-beta.1. This document records all changes made relative to the
upstream baseline.

---

## Changes in Commit `0da395a5`

### 1. Deployment Configuration (`config.js`)

**Nature:** Configuration only — no source code logic changed.

| Parameter | Upstream default | SAGRIS value | Reason |
|---|---|---|---|
| `catalogUrl` | `null` | `https://odcube.landimage.info/stac` | Points browser to ODC STAC API |
| `catalogTitle` | `"STAC Browser"` | `"SAGRIS Sentinel-1 Data Cube"` | Branding |
| `pathPrefix` | `"/"` | `"/browser/"` | Served under nginx sub-path |
| `allowedApiMethods` | *(not set)* | `["GET", "POST"]` | Required for ODC STAC API search compatibility |

**Note on `allowedApiMethods`:** ODC Explorer's STAC `/search` endpoint requires POST
requests for filtered queries. Without explicitly allowing POST, search functionality
fails silently against ODC backends. This may be relevant for other ODC deployments.

---

### 2. Search Results Export Feature (`src/views/Search.vue`)

**Nature:** New feature — added GeoJSON and CSV export buttons to the search results view.

**Motivation:** The SAGRIS catalog contains ~850,000 datasets. Users performing spatial
or temporal searches need to download result sets for further analysis in GIS tools
(QGIS, ArcGIS, Python/geopandas) without requiring API access.

**Behaviour:**
- Export buttons appear only when search results are present and it is not a collection-level search
- Both exports operate on the current results page only; the button label shows the item count
- No server-side changes required — export is entirely client-side

**GeoJSON export (`exportGeoJSON`):**
- Exports a valid GeoJSON `FeatureCollection`
- Each feature includes: `id`, `geometry`, `properties`, `assets`, `collection`, `links`
- Output file: `stac_search_results.geojson`
- MIME type: `application/geo+json`

**CSV export (`exportCSV`):**
- Exports tabular data with columns: `id`, `collection`, `datetime`, `bbox`, `asset_href`
- `asset_href` is taken from the first asset key if multiple assets exist
- All values are quoted and double-quote escaped (RFC 4180 compliant)
- Output file: `stac_search_results.csv`

**UI addition (template section):**
```html
<div v-if="results.length > 0 && !isCollectionSearch" class="export-buttons mt-3 mb-3">
  <b-button variant="outline-secondary" size="sm" @click="exportGeoJSON" class="me-2">
    ⬇ Download GeoJSON
  </b-button>
  <b-button variant="outline-secondary" size="sm" @click="exportCSV">
    ⬇ Download CSV
  </b-button>
  <small class="ms-2 text-muted">{{ results.length }} item(s) on current page</small>
</div>
```

---

## Known ODC STAC API Compatibility Issues (Resolved During Deployment)

The following issues were encountered when connecting STAC Browser v5.0.0-beta.1
to ODC Explorer's STAC API. They are documented here as guidance for other ODC deployments
and as potential candidates for upstream bug reports or fixes.

### Issue A: Media Type Mismatch on Search Endpoint
**Symptom:** Search results not loading or silently failing.  
**Cause:** ODC Explorer returns `application/json` content-type on the `/search` endpoint.
STAC Browser v5 expects `application/geo+json` for search responses.  
**Workaround:** Setting `allowedApiMethods: ["GET", "POST"]` in `config.js` partially
addresses this. Full resolution may require a fix on either the ODC Explorer side or
a more permissive media type check in STAC Browser.

### Issue B: Missing or Malformed Collection Links
**Symptom:** Collections not appearing or appearing incorrectly in the browser.  
**Cause:** ODC Explorer's STAC API collection responses omit certain link relations
expected by STAC Browser v5.  
**Status:** Resolved through ODC Explorer configuration adjustments (server-side).

### Issue C: Duplicate Collection Display
**Symptom:** Same collection appearing multiple times in the collections listing.  
**Cause:** STAC Browser v5 processes both the root catalog links and the `/collections`
endpoint, causing duplicates when ODC Explorer returns collections in both places.  
**Status:** Resolved through ODC Explorer configuration adjustments (server-side).

---

## Build Instructions

### Prerequisites
- Node.js 18+ 
- npm 9+

### Install dependencies
```bash
cd /opt/stac-browser
npm install
```

### Build for production
```bash
npm run build
```
Output is written to `dist/`. Copy or serve this directory via nginx.

### Nginx configuration
The browser is served at `/browser/` path prefix. Ensure nginx is configured with:
```nginx
location /browser/ {
    alias /opt/stac-browser/dist/;
    try_files $uri $uri/ /browser/index.html;
}
```

---

## Deployment Environment

- **Server:** Ubuntu 22.04 LTS
- **Web server:** nginx
- **ODC Explorer version:** current stable (datacube-explorer / cubedash)
- **STAC API base URL:** `https://odcube.landimage.info/stac`
- **Browser URL:** `https://odcube.landimage.info/browser/`
- **Data:** Sentinel-1 RTC GRD, VV and VH polarizations, Europe 2015–2026

---

## Future Work

- Submit export feature (Search.vue) as a pull request to upstream radiantearth/stac-browser
- Open upstream issues for media type mismatch and collection link problems (Issues A, B, C above)
- Extend deployment to cover Africa and Middle East regions (new ODC product collections)

