# Maikal–Sarhi Tourism Circuit — EOI Project Information Portal

**Public URL:** https://mptb.in/Maikal–Sarhi  
**Cloudflare Worker:** `narmada-cruise-atlas`  
**workers.dev URL:** https://narmada-cruise-atlas.mptb.workers.dev

## Purpose
Public-facing project information portal for the Maikal–Sarhi Tourism Circuit (Bargi–Kanha), including resort asset particulars, official property photographs, historical resort operating performance, route coordinates, the WAPCOS hydrographic survey reference, terminal/layout information, project scope, commercial models, regulatory and safety framework, applicant information and official MPTB contact details.

## Project particulars
- Maikal Resort to the proposed Tintni / Zilahri Ghat landing: approximately 67 km by water and 4–4.5 hours.
- Tintni / Zilahri Ghat to MPT Jungle Resort, Sarhi: approximately 63 km by road and 1.5 hours.
- Indicative combined journey: approximately 5.5–6 hours, including sightseeing stops and refreshments.
- Resort asset schedules, coordinates and five-year occupancy / ARR data are presented as stated in the EOI.

## Hydrographic reference
- WAPCOS Limited's final hydrographic survey report records a survey period of 30 August to 15 October 2018, covering approximately 80 km from Maikal Resort towards Mandla.
- The report includes sixteen 5 km sounding sections, ten survey benchmarks, reservoir level references and proposed navigation aids.
- The two layout drawings identify terminal references, fishing zones, route alignment and survey benchmarks.
- All WAPCOS soundings are historical survey-period values. They are not current depths, a present navigation clearance, an approved channel, or vessel-specific depth clearance. The report and drawings also state that the survey drawings are not to be used for navigation.
- The WAPCOS report's terminal table names Sahastra Dhara for Terminal 04; the accompanying drawing labels Terminal 04 as Surangdeori. The portal retains both source labels and notes the difference.
- The working GeoJSON remains an indicative location/route layer, not a certified navigation chart.

## Property photographs
Resort photographs are linked from the official MPSTDC property galleries:
- MPT Maikal Resort, Bargi: https://mpstdc.com/accommodation/Bargi/MPT-Maikal-Resort-Bargi
- MPT Jungle Resort, Sarhi: https://mpstdc.com/accommodation/Kanha/MPT-Jungle-Resort-Sarhi-Kanha

## Files
- `index.html` — page source
- `worker.js` — deployed self-contained Worker source
- `data/route.geojson` — working route geometry
- `route-data.js` — earlier route visualisation source
- `documents/Narmada_Cruise_Google_Earth_Cinematic.kmz` — Google Earth reference pack

## Routing
- New public route: `mptb.in/Maikal%E2%80%93Sarhi*`
- Legacy route: `mptb.in/BargiCruise-Arthmitra*` redirects to the new route.
- The MPTB homepage and other site routes are not changed.
