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
**Symptom:** Clicking the [Search] button on a collection landing page returned an error
page, making search functionality completely non-functional.  
**Cause:** ODC Explorer returns `application/json` content-type on the `/search` endpoint.
STAC Browser v5 expects `application/geo+json` for search responses and rejected the result.  
**Fix — two-part solution:**

Part 1 — `config.js`: set `allowedApiMethods: ["GET", "POST"]` to enable POST requests
to the ODC STAC API search endpoint.

Part 2 — nginx `subs_filter`: rewrite the media type string in ODC Explorer's JSON
responses on the fly, before they reach the browser:
```nginx
proxy_set_header Accept-Encoding "";
subs_filter_types application/json;
subs_filter '"type":"application/json","title":"Item Search"' '"type":"application/geo+json","title":"Item Search"';
```
The `proxy_set_header Accept-Encoding ""` line is required to disable gzip compression
from the upstream, otherwise `subs_filter` cannot inspect or rewrite the response body.
This nginx-level rewrite is the definitive fix — without it, STAC Browser v5 silently
rejects the search endpoint regardless of `allowedApiMethods`.

### Issue B: Missing Collection Links in Search Dropdown
**Symptom:** After Issue A was resolved and search became functional, collections were
not listed in the collection drop-down menu within the search interface.  
**Cause:** ODC Explorer's STAC API omits the collections link relation in the root
catalog response in the format expected by STAC Browser v5.  
**Fix — nginx `subs_filter`:** inject a correctly formed collections link into ODC
Explorer's root catalog response:
```nginx
subs_filter '"rel":"search"' '"rel":"data","href":"https://odcube.landimage.info/stac/collections","type":"application/json","title":"Collections"';
```
This rewrites the `search` link relation to also inject the collections endpoint
reference, allowing STAC Browser v5 to discover and populate the collections list.

### Issue C: Duplicate Collection Display on Browser Landing Page
**Symptom:** The Browser landing page showed duplicate entries for every collection.
Several of the duplicate entries returned error pages when clicked.  
**Cause:** STAC Browser v5 processes both the root catalog links and the `/collections`
endpoint, causing duplicates when ODC Explorer returns collections in both places.
This was the first issue encountered during initial Browser testing.  
**Status:** Resolved through ODC Explorer server-side configuration adjustments.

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

Two services are served from the same domain on port 5000 (SSL termination handled upstream):
- `https://odcube.landimage.info` → ODC Explorer (cubedash), proxied from `127.0.0.1:5001`
- `https://odcube.landimage.info/browser` → STAC Browser (redirect to trailing slash)
- `https://odcube.landimage.info/pics/` → Static preview/thumbnail images from NFS

```nginx
server {
    listen 5000;
    server_name _;
    absolute_redirect off;

    # Redirect /browser to /browser/
    location = /browser {
        return 301 /browser/;
    }

    # STAC Browser — built dist served as static files
    location /browser/ {
        alias /opt/stac-browser/dist/;
        try_files $uri $uri/ /browser/index.html;
    }

    # Preview/thumbnail images from NFS storage
    location /pics/ {
        alias /opt/sagris/S1/GRD/images/pics/;
        expires 7d;
        add_header Cache-Control "public, immutable";
        add_header Access-Control-Allow-Origin "*";
    }

    # ODC Explorer / STAC API proxy with CORS and response rewriting
    location / {
        proxy_pass http://127.0.0.1:5001/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_read_timeout 120s;

        # Required for subs_filter to work — disables upstream gzip compression
        proxy_set_header Accept-Encoding "";

        # Fix Issue A: rewrite search endpoint media type for STAC Browser v5
        subs_filter_types application/json;
        subs_filter '"type":"application/json","title":"Item Search"' '"type":"application/geo+json","title":"Item Search"';

        # Fix Issue B: inject collections link relation missing from ODC Explorer
        # Strategy: replace "rel":"search" with the collections link, then restore
        # "rel":"search" at the end — so both links are present in the response
        subs_filter '"rel":"search"' '"rel":"data","href":"https://odcube.landimage.info/stac/collections","type":"application/json","title":"Collections"},{"rel":"search"';

        # CORS headers
        add_header Access-Control-Allow-Origin "*" always;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Content-Type, Accept" always;

        # Handle preflight requests
        if ($request_method = 'OPTIONS') {
            add_header Access-Control-Allow-Origin "*";
            add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
            add_header Access-Control-Allow-Headers "Content-Type, Accept";
            add_header Content-Length 0;
            return 204;
        }
    }
}
```

**Important:** The `nginx_substitutions_filter` module (`ngx_http_subs_filter_module`)
must be installed for the `subs_filter` directives to work. On Ubuntu 22.04:
```bash
sudo apt install libnginx-mod-http-subs-filter
```

**Nginx site config file:** `/etc/nginx/sites-available/odc-explorer`

---

## Deployment Environment

- **Server:** Ubuntu 22.04 LTS
- **Web server:** nginx
- **ODC Explorer version:** current stable (datacube-explorer / cubedash)
- **STAC API base URL:** `https://odcube.landimage.info/stac`
- **Browser URL:** `https://odcube.landimage.info/browser/`
- **Data:** Sentinel-1 RTC GRD, VV and VH polarizations, Europe 2015–2026

---

## Acknowledgements

This work was carried out by Geomatrix UAB as part of the SAGRIS project — Open Data Cube of Analysis-Ready SAR Data — funded by the European Space Agency (ESA) under the General Support Technology Programme (GSTP).

The SAGRIS Sentinel-1 Data Cube provides open access to analysis-ready SAR imagery
covering Europe (2015–2026), serving agricultural monitoring, land cover mapping,
and environmental applications.

    ESA GSTP Programme: https://www.esa.int/Enabling_Support/Space_Engineering_Technology/GSTP
    SAGRIS Data Cube: https://odcube.landimage.info
    Geomatrix UAB: https://www.geomatrix.lt

---

## Future Work

- Submit export feature (Search.vue) as a pull request to upstream radiantearth/stac-browser
- Open upstream issues for media type mismatch and collection link problems (Issues A, B, C above)
- Extend deployment to cover Africa and Middle East regions (new ODC product collections)

