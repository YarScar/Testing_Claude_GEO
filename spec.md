# Kensington Litter Index Globe - Spec

## 1. Summary
A public, desktop-only web app that shows Philadelphia's official Litter Index on a 3D globe, starting zoomed in on Kensington. Each street hundred-block is a colored line (green = clean, maroon = heavy litter). **10-second core action: click a block and see its litter score.** To answer "relative to other neighborhoods," the app also has a toggleable neighborhood layer, and the info panel shows the clicked block's score next to its neighborhood's score and the city-wide comparison. Free and open data only.

## 2. Stack (verified 2026-12-09 via `npm view`)
| Package | Version | Why |
|---|---|---|
| react, react-dom | 19.3.1 | UI. resium peer is `react >=18.2.0`, so OK |
| vite | 8.4.2 | Build tool. Needs Node `^20.19.0 \|\| >=22.12.0` |
| typescript | 7.0.2 | Types |
| cesium | 1.148.1 | Globe. resium peer is `cesium 1.x`, so OK |
| resium | 1.29.0 | React components for Cesium |
| vite-plugin-cesium | 1.2.23 | Copies Cesium assets, sets base URL. Peers: `cesium ^1.95.0`, `vite >=2.7.1` |
| @vitejs/plugin-react | 6.3.1 | Peer is `vite ^8.0.0` (it also lists other peers, see section 13) |

Notes: scaffold with the official Vite React-TS template and keep whatever React plugin it installs, rather than hand-pinning it. Pin `cesium` and `resium` to exact versions after the first successful install.

## 3. Features
### Must have (MVP)
- [ ] App loads with the globe already flown to Kensington (no manual navigation needed).
- [ ] Block layer: every hundred-block line is colored by its score band (bands in section 4). Not-surveyed blocks are grey.
- [ ] Clicking a block opens a panel with: street name, hundred-block label, score (1-4 scale, one decimal), color band, year.
- [ ] The panel also shows the score of the neighborhood the block sits in and the neighborhood's rank vs other Philadelphia neighborhoods (e.g. "Kensington: 2.6, rank 41 of 100"). Rank is computed in the app from the neighborhood layer.
- [ ] Toggle button: show/hide the neighborhood comparison layer (neighborhood polygons colored by score). Clicking a polygon shows its name and score.
- [ ] Search box: type an address or place, camera flies there.
- [ ] Legend explaining colors and the 1-4 scale.
- [ ] On-screen credits for Cesium, imagery and the City of Philadelphia data.
### Nice to have (later)
- [ ] Year selector (data spans 2017-2025, see section 4). Not chosen for MVP; MVP shows the most recent year.
- [ ] Litter-type breakdown in the panel (the block layer has per-type fields, see section 4).
- [ ] "Worst 10 blocks in view" list.
### Out of scope
- Google Photorealistic 3D Tiles (needs billing and is a paid product; see section 13).
- User accounts, saving data, reporting litter, mobile layout, 3D OSM buildings.

## 4. Data (free and open only)

### 4.1 Litter Index - Block scores (primary)
- **Type:** ArcGIS FeatureServer, polyline layer, one line per street hundred-block, multiple years in one layer.
- **Landing page:** https://www.opendataphilly.org/datasets/litter-index
- **GeoJSON download link (from that page):** `https://services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Litter_Index_Blocks/FeatureServer/1/query?outFields=*&where=1%3D1&f=geojson`
- **Layer id:** 1 (layer name `Litter_Index_Blocks`). Max record count 2000 per query; supported formats JSON, geoJSON, PBF.
- **Verified fields:** `year`, `seg_id`, `lr_hundred_block`, `hundred_block_score`, `streets_hundred_block_score`, `street_class`, `street_class_name`, `score_color`, `mid_x`, `mid_y`, `objectid`, plus integer `litter_type_*` fields (oversized, vehicular, textile, construction, takeout_beverage, bottles_cans, furniture, food, paper_product, pet_waste, plastic_bags, ppe, food_wrappers, syringes, takeout, tires, trash_bags, none).
- **Score scale:** 1 to 4; 1 = minimal litter, 4 = extremely littered (source: Streets Dept layer description).
- **Color bands (`score_color`):** GREEN 1.0-1.75, YELLOW 1.75-2.25, ORANGE 2.25-2.75, RED 2.75-3.25, MAROON >3.25, GREY not surveyed. Use the city's own band colors: GREEN [75,200,90], YELLOW [242,217,18], ORANGE [255,170,0], RED [255,0,0], MAROON [168,0,0], GREY [161,161,161].
- **Coverage varies by year** (per layer description): 2017 and 2018 had many departments surveying; 2022 Streets; 2023 Streets, PWD, PPR; 2024 Streets/Sanitation; 2025 Office of Clean and Green and TCB. Not every block is surveyed every year.
- **Key needed:** none seen. **License:** "City of Philadelphia License" (terms: https://metadata.phila.gov/#help/help-faqs/what-are-the-terms-of-use/). Data is provided "as is" with no warranty.
- **Attribution text:** not specified by the source. Assumption: "Litter Index data: City of Philadelphia Streets Department, via OpenDataPhilly."
- **Updated:** dataset says it is updated annually; layer data last edited 9/23/2026 per the service page.
- **Rate limits / CORS:** not verified, see section 13.
- **Sample record:** not verified - agent must inspect the live response in milestone 3.

### 4.2 Litter Index - Neighborhood scores (comparison)
- **Type:** ArcGIS FeatureServer, polygon layer (neighborhood scores 2017-2025).
- **API link (from the landing page):** `https://services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Litter_Index_Neighborhoods/FeatureServer/0/query?outFields=*&where=1%3D1`
- **GeoJSON download link (from the landing page):** `https://hub.arcgis.com/api/v3/datasets/e1ec1f8db88e455ea301167c2b20d081_0/downloads/data?format=geojson&spatialRefId=4326&where=1%3D1`
- **Fields:** not verified. TODO verify: field names for neighborhood name, score, year.
- **Same license, key and attribution as 4.1.**
- **Sample record:** not verified - agent must inspect the live response in milestone 3.

### 4.3 Kensington boundary
Kensington has no official boundary; sources disagree and Fishtown is no longer counted as part of it (Wikipedia). The app must not draw its own boundary. It uses whatever the city neighborhood layer calls Kensington. TODO verify: that a feature named Kensington exists in the neighborhood layer.

## 5. Globe setup
- **Imagery:** Cesium default (ion) imagery. **Terrain:** `terrain: Cesium.Terrain.fromWorldTerrain()` passed to the Viewer (verified in Cesium docs; options `requestWaterMask`, `requestVertexNormals` default false, leave off).
- **Buildings:** none. **3D tiles:** none.
- **Loading lines:** `Cesium.GeoJsonDataSource.load(data, { clampToGround, stroke, strokeWidth, credit })` (all verified options). With `clampToGround: true`, lines are drawn as corridors (width in meters), which hug the terrain. Style each entity by `score_color` after load, and set a `credit` string.
- **Querying:** request only the latest year and only the Kensington area. TODO verify: ArcGIS query params for this (`where` on `year`, spatial `geometry` filter, `resultOffset` paging with the 2000-record cap).
- **Initial camera:** fly to the Kensington neighborhood feature's bounds once the neighborhood layer loads. Fallback if that fails: lon -75.12222, lat 39.98083 (Wikipedia coordinates for the historic Kensington District, see section 14); height TODO chosen by the agent in milestone 2 by eye.
- **Interactions:** click picks an entity, shows panel; layer toggle; search via Cesium's built-in geocoder (`IonGeocoderService`, uses the ion token with the `geocode` scope).
- **Performance:** enable `requestRenderMode: true`; load only the current year and area; keep entity count in check.
- **Credits:** Cesium ion credits appear automatically; add the data credit from 4.1 on screen.

## 6. UI
- **Layout:** globe full screen. Left side panel (collapsible) with the info panel for the clicked block. Top-right: search. Bottom-left: legend. Top-left: layer toggle button.
- **Look:** clean and minimal. Light theme, white panels with soft shadow, one sans-serif font, no decoration. Desktop only, no mobile rules; set a minimum width of 1024px.
- **Empty state:** panel says "Click a street block to see its litter score."
- **Loading:** small spinner over the globe until block data arrives.
- **Error states:** data fetch fails -> banner "Couldn't load litter data. Try again" with retry button; no block with data at a click spot -> panel says "Not surveyed this year."
- **Wording:** always say the score is "1 (minimal litter) to 4 (extremely littered)." Add a one-line note that coverage varies by year.

## 7. Project structure
```
src/
  main.tsx, App.tsx
  components/  GlobeView.tsx, BlockInfoPanel.tsx, Legend.tsx, LayerToggle.tsx, SearchBox.tsx
  hooks/       useLitterBlocks.ts, useNeighborhoods.ts
  lib/         cesium.ts (token, viewer options), scoreBands.ts (band colors), rank.ts
  types/       litter.ts
.env.example   (VITE_CESIUM_ION_TOKEN= empty)
```

## 8. Cesium ion token and env (free account)
- Sign up free at ion.cesium.com -> Access Tokens -> Create token.
- Use a NEW token (not the default; the default is meant for development, not production). Scopes: `assets:read` and `geocode` only (geocode is needed for the search box). Limit to selected assets if possible.
- Allowed URLs: `http://localhost:5173` and the final Vercel domain(s) (add after first deploy; include the preview domain if needed).
- Local: `.env.local` with `VITE_CESIUM_ION_TOKEN=...`; commit `.env.example` with an empty value; `.env*` in `.gitignore`.
- Code: `Ion.defaultAccessToken = import.meta.env.VITE_CESIUM_ION_TOKEN`, set before creating the Viewer.
- Honest note: a browser token is visible to users, so URL restrictions and minimal scopes are the protection, not secrecy.
- Cesium's built-in demo token is for evaluation only; never ship it.
- Free Community plan (cesium.com/platform/cesium-ion/pricing): 5 GB storage, 15 GB/month streaming, "personal and non-commercial use." See section 13 for the public-app question.

## 9. Vite config
`vite-plugin-cesium` and the React plugin in `plugins`. The plugin handles Cesium assets and base URL. After build, run `npm run preview` and check the browser console for asset 404s.

## 10. Deploy to Vercel (free Hobby)
1. Push to GitHub. 2. Vercel -> Add New Project -> import repo (preset Vite, build `npm run build`, output `dist`). 3. Settings -> Environment Variables: add `VITE_CESIUM_ION_TOKEN` for Production, Preview, Development. 4. Deploy, then add the live URL to the token's Allowed URLs. 5. Redeploy after any env var change (Vite bakes values in at build time).

## 11. Build plan for the agent
1. Scaffold Vite React TS, install deps, blank globe renders (terrain on).
2. Token via env, base layers, fly to fallback Kensington coordinates.
3. Inspect the live responses of both data layers (fields, CORS, record counts). Update section 13 with what you find. Then load blocks for the latest year in the Kensington area, colored by band.
4. Click panel, neighborhood layer + toggle, rank calculation, search box.
5. UI polish, legend, credits, error/empty states.
6. `npm run build && npm run preview` check, then deploy.

## 12. Acceptance checklist
- [ ] Opens already zoomed on Kensington; blocks are visibly colored.
- [ ] Clicking a block shows street, block, score, band, year, neighborhood score and rank.
- [ ] Clicking a grey block says "Not surveyed this year."
- [ ] Neighborhood toggle shows/hides polygons; clicking one shows name and score.
- [ ] Searching a Philadelphia address flies the camera there.
- [ ] Legend and data/Cesium credits visible at all times.
- [ ] No console errors; no token in git; works on the Vercel URL.

## 13. Assumptions, TODO verify, open questions
**Assumptions (correct me if wrong)**
- MVP shows the most recent year only; year selector is "nice to have."
- "Kensington" = the feature the city's neighborhood layer calls Kensington.
- Data attribution wording in 4.1 is my suggestion; the source gave none.
- Use is non-commercial (see below).

**TODO verify (not confirmed this session)**
- Neighborhood layer field names; a "Kensington" feature exists; neighborhood count for the rank.
- Whether the FeatureServer allows browser requests from another origin (CORS) and has rate limits. If blocked, add a small Vercel `/api/` proxy.
- ArcGIS query params for year/area filtering and paging.
- How many blocks Kensington has in the latest year and how many are surveyed (2025 was surveyed by Clean and Green and TCB, so coverage may differ from earlier years).
- Which geocoding provider ion's default geocoder uses, and its current monthly quota: the ion pricing page I read lists 5,000 geocodes/month, while an older Cesium tutorial says 50,000. Check cesium.com/platform/cesium-ion/pricing before launch.
- Whether `@vitejs/plugin-react` 6.3.1's extra peers (`oxc-transform-react`, `@rolldown/plugin-babel`, `babel-plugin-react-compiler`) are required. The official Vite template should resolve this.
- Initial camera height.

**Open question / risk**
- The ion Community plan is for "personal and non-commercial use," and Cesium says to contact them if you plan to integrate ion into solutions used outside your organization. A public app may fall under that. Read the ion terms and ask Cesium if unsure before going public.
- Google Photorealistic 3D Tiles were requested but excluded: Google requires billing to be enabled and lists the product in its Enterprise tier with only 1,000 free requests. If you later want it, that is a paid decision.

## 14. Sources (accessed 2026-12-09)
- Litter Index dataset (links, license, update note): https://www.opendataphilly.org/datasets/litter-index
- Blocks layer fields, bands, coverage by year: https://services.arcgis.com/fLeGjb7u4uXqeF9q/ArcGIS/rest/services/Litter_Index_Blocks/FeatureServer/layers
- 1-4 scale and what scores mean: https://phila.gov/2018-02-14-how-were-measuring-progress-towards-a-litter-free-philadelphia and https://services.arcgis.com/fLeGjb7u4uXqeF9q/ArcGIS/rest/services/Litter_Index/FeatureServer/0
- Terrain API: https://cesium.com/learn/cesiumjs/ref-doc/Terrain.html and https://cesium.com/learn/cesiumjs-learn/cesiumjs-terrain/
- GeoJsonDataSource options: https://cesium.com/learn/cesiumjs/ref-doc/GeoJsonDataSource.html and https://cesium.com/downloads/cesiumjs/releases/1.72/Build/Documentation/GeoJsonDataSource.html
- Geocoder: https://cesium.com/learn/cesiumjs/ref-doc/IonGeocoderService.html
- Token scopes and allowed URLs: https://cesium.com/learn/ion/cesium-ion-access-tokens
- ion plan limits: https://cesium.com/platform/cesium-ion/pricing/ and https://cesium.com/platform/cesium-ion/pricing-demo/ ; geocode quota (older figure): https://cesium.com/docs/tutorials/optimizing-quotas/
- Google billing/pricing (reason for exclusion): https://developers.google.com/maps/documentation/tile/usage-and-billing and https://developers.google.com/maps/billing-and-pricing/pricing-categories
- Kensington boundaries disputed; Fishtown no longer included: https://www.wikipedia.org/wiki/Kensington,_Philadelphia
- Fallback coordinates (historic Kensington District): https://wiki.riteme.site/wiki/Kensington,_PA
- Package versions and peer dependencies: `npm view` run 2026-12-09
