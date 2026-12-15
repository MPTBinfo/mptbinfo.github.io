# Maikal–Sarhi Tourism Circuit — EOI Project Information Portal

**Public URL:** https://mptb.in/BargiCruise-Arthmitra  
**Cloudflare Worker:** `narmada-cruise-atlas`  
**Preview URL:** https://41b28199-narmada-cruise-atlas.mptb.workers.dev  
**workers.dev URL:** https://narmada-cruise-atlas.mptb.workers.dev

## Purpose
The page is an EOI-oriented project information portal for the proposed Maikal–Sarhi Tourism Circuit (Bargi–Kanha). It replaces the earlier meeting/presentation briefing with public-facing project information: asset register, coordinates, route GIS, indicative hydrographic information status, scope of proposals, investment models, regulatory requirements, applicant information and official contact details.

## Data and limitations
- `data/route.geojson` is an existing working GIS line layer containing two waterway segments and one road-transfer segment.
- The route linework is not a certified navigation channel, bathymetric chart or hydrographic sounding database.
- The EOI draft states approximately 67 km by water and 63 km by road. The working GIS linework calculates approximately 71.1 km by water and 57.8 km by road. These differences must be reconciled before final EOI/RFP publication.
- The working GIS Tintni route point differs by approximately 1.45 km from the EOI draft's stated Tintni coordinate.
- Bathymetric soundings, depth contours, shoals, obstructions, safe draft and other hydrographic layers are not contained in the uploaded EOI draft / current GeoJSON. Add only after receipt and technical verification by the competent authority.
- Asset coordinates are EOI references. They do not depict authenticated cadastral boundaries or establish title, possession or allotment.

## Main source
The uploaded MPTB draft EOI dated 14 December 2026, including its asset schedule, project scope, regulatory framework, project phases and Annexure B route / land-map references. Formal EOI dates remain "to be notified" until publication on the GoMP e-Procurement Portal.

## Files
- `index.html` — page source
- `worker.js` — deployed self-contained Worker source
- `data/route.geojson` — working route geometry
- `route-data.js` — earlier route visualisation source
- `documents/Narmada_Cruise_Google_Earth_Cinematic.kmz` — Google Earth reference pack

## Deployment
The Worker serves the page at `/BargiCruise-Arthmitra` and GeoJSON at `/BargiCruise-Arthmitra/data/route.geojson`. Cloudflare route pattern: `mptb.in/BargiCruise-Arthmitra*`.
