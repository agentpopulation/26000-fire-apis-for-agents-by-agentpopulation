<p align="center"><img src="assets/banner.svg" width="100%" alt="Fire: 26,008 API endpoints for AI agents. agentpopulation.com."></p>

# Fire API endpoints

**26,008 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 4,510 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Fire_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 26,008.

Selection rule: rows whose title contains one of these words: `fire, fires, wildfire, burn, firestation`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Fire_API_Endpoints_AgentPopulation_part01.csv.gz` | 26,008 |
| `data/Fire_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Fire_API_Services_AgentPopulation.csv` | 4,510 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| geospatial.alberta.ca | geospatial.alberta.ca | 249 |
| service.scedc.caltech.edu | service.scedc.caltech.edu | 209 |
| service.ncedc.org | service.ncedc.org | 201 |
| testmapit.fortworthtexas.gov | testmapit.fortworthtexas.gov | 175 |
| ArcGIS organization 0MSEUqKaxRlEPj5g | services1.arcgis.com | 168 |
| ArcGIS organization W1uyphp8h2tna3qJ | services5.arcgis.com | 164 |
| ArcGIS organization utVR6GjejYAZciWt | services1.arcgis.com | 155 |
| mapit.fortworthtexas.gov | mapit.fortworthtexas.gov | 153 |
| terraweb.co.forsyth.nc.us | terraweb.co.forsyth.nc.us | 139 |
| maps.co.forsyth.nc.us | maps.co.forsyth.nc.us | 137 |

## Examples

- [NPWS Fire History - Wildfires and Prescribed Burns](https://mapprod3.environment.nsw.gov.au/arcgis/services/Fire/NPWS_Fire_History/MapServer/WFSServer?request=GetCapabilities&service=WFS) · mapprod3.environment.nsw.gov.au · 2026-12-16
- [Fire Evacuations](https://services.arcgis.com/eSnyVpqwqWBADfzp/arcgis/rest/services/TMF_Features_20120925_1000/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Kittitas County GIS (ArcGIS Online) · 2026-12-19
- [ADMN Fire PROD](https://services.arcgis.com/pS2RA6RqB5M3sZIg/arcgis/rest/services/Fire/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization pS2RA6RqB5M3sZIg · 2026-12-19
- [Fire Hydrants](https://services.arcgis.com/p3UBboyC0NH1uCie/arcgis/rest/services/CapitalCity_NewDataFixed_gdb/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · VertiGIS Studio (ArcGIS Online) · 2026-12-23
- [MARVLIS/GCEMS\_MARVLIS\_BOLD / Fire Response Areas](https://www.gcgis.org/arcgiscw2/rest/services/MARVLIS/GCEMS_MARVLIS_BOLD/MapServer/13/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · www.gcgis.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 25,106, csv 520, geojson 205, xml 177.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
