# Bull Corridor Map (Leaflet Bundle)

This folder contains a self-contained Leaflet web map and a normalized GeoJSON registry for the **Bull Corridor** overlay.

## Files
- `index.html` — the web map (opens in a browser; host this with GitHub Pages).
- `data/bull_corridor_master_registry.geojson` — the canonical overlay (edit/replace to update the map).
- `schema.json` — canonical field schema.

## How to publish (GitHub Pages)
1. Create a public GitHub repo, e.g., `bull-corridor-map`.
2. Copy everything in this folder into the repo (suggest `docs/` as the root for Pages).
3. Enable **Settings → Pages → Branch: main, Folder: /docs** (or root).
4. Your map will be live at the Pages URL. Each update is just committing a new GeoJSON.

## Basemap (AWMC / CAWM)
The map ships with OpenStreetMap by default and a placeholder for the **CAWM (AWMC) ancient basemap**.
- Open `index.html` and replace the placeholder URL `https://REPLACE_WITH_CAWM_XYZ/{z}/{x}/{y}.png` with the official CAWM XYZ URL once you have it.
- Keep the proper attribution string for AWMC/CAWM.

## Data schema (canonical)
{
  "description": "Canonical field schema for Bull Corridor Master Registry",
  "fields": [
    {
      "name": "id",
      "type": "string",
      "notes": "stable slug id (unique)"
    },
    {
      "name": "site_name",
      "type": "string"
    },
    {
      "name": "modern_locale",
      "type": "string"
    },
    {
      "name": "segment",
      "type": "string",
      "notes": "Corridor branch/region label"
    },
    {
      "name": "tier",
      "type": "string",
      "notes": "3/4-level strength; if used"
    },
    {
      "name": "node_roles",
      "type": "string",
      "notes": "Window;Threshold;Cella (semicolon-separated)"
    },
    {
      "name": "function_tags",
      "type": "string"
    },
    {
      "name": "date_range",
      "type": "string"
    },
    {
      "name": "coord_confidence",
      "type": "string",
      "notes": "unspecified/uncertain/etc."
    },
    {
      "name": "awmc_layer",
      "type": "string"
    },
    {
      "name": "awmc_label",
      "type": "string"
    },
    {
      "name": "notes",
      "type": "string"
    },
    {
      "name": "key_refs",
      "type": "string",
      "notes": "Chicago NB short refs"
    },
    {
      "name": "diaspora_vector",
      "type": "string"
    },
    {
      "name": "format_bundle",
      "type": "string"
    },
    {
      "name": "marker_shape",
      "type": "string"
    },
    {
      "name": "marker_color",
      "type": "string"
    },
    {
      "name": "marker_icon",
      "type": "string"
    },
    {
      "name": "last_update_utc",
      "type": "string",
      "format": "date-time"
    }
  ]
}

## Styling logic
- **Color** encodes `segment` (Corridor branch).
- **Popups** show `site_name`, `modern_locale`, `segment`, `tier`, `node_roles`, `date_range`, `awmc_*`, `key_refs`, `notes`.
- Basic **filters**: checkboxes for `node_roles` and `segment`; **search** on site name/locale.

## Updating the data
- Edit `data/bull_corridor_master_registry.geojson` in any GIS, or regenerate via script.
- Ensure `id` remains stable for each site if possible.
- Valid CRS is WGS84 (GeoJSON default).

## Notes
- Some fields from your source files were mapped: 
  - `Site` → `site_name`
  - `Area` → `segment`
  - `Badges` → `node_roles` (heuristic; Window/Threshold/Cella if found)
  - `Status` → `coord_confidence` (sets to `uncertain` if suggests ambiguity)
- You can always refine these in the GeoJSON as your catalog matures.
