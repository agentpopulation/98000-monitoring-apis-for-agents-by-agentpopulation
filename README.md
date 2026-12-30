<p align="center"><img src="assets/banner.svg" width="100%" alt="Monitoring stations: 98,280 API endpoints for AI agents. agentpopulation.com."></p>

# Monitoring stations API endpoints

**98,280 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 6,191 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Monitoring_stations_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 98,280.

Selection rule: rows whose title contains one of these words: `monitoring, station, stations, gauge`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Monitoring_stations_API_Endpoints_AgentPopulation_part01.csv.gz` | 98,280 |
| `data/Monitoring_stations_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Monitoring_stations_API_Services_AgentPopulation.csv` | 6,191 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| geofon.gfz.de | geofon.gfz.de | 19,747 |
| seisdata.epos-france.fr | seisdata.epos-france.fr | 6,814 |
| service.scedc.caltech.edu | service.scedc.caltech.edu | 6,528 |
| service.ncedc.org | service.ncedc.org | 4,508 |
| auspass.edu.au | auspass.edu.au | 4,316 |
| wcc.sc.egov.usda.gov | wcc.sc.egov.usda.gov | 3,208 |
| eida.ethz.ch | eida.ethz.ch | 2,482 |
| www.imis.bfs.de | www.imis.bfs.de | 2,441 |
| www.orfeus-eu.org | www.orfeus-eu.org | 2,359 |
| nrfaapps.ceh.ac.uk | nrfaapps.ceh.ac.uk | 1,600 |

## Examples

- [Bathing water quality and monitoring stations (data)](https://geolatvija.lv/api/v1/atom/3a8cc321-3838-48a4-82ad-914ca2853ca3/serviceatoma) · geolatvija.lv · 2026-12-16
- [Police Stations](https://services8.arcgis.com/tYbyA2CnUcjfSnwp/arcgis/rest/services/Police_Stations/FeatureServer/187/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · KCI Asset Management / Geospatial Solutions (ArcGIS Online) · 2026-12-19
- [CMMS/CMMSVIEWER / Sanitary Sewer Lift Station](http://maps.ocparks.com/arcgis/rest/services/CMMS/CMMSVIEWER/MapServer/118/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.ocparks.com · 2026-12-25
- [FDSN station CJ.T1745 T001745](https://service.scedc.caltech.edu/fdsnws/station/1/query?network=CJ&station=T1745&level=station&format=text) · service.scedc.caltech.edu · 2026-12-26
- [FDSN station 1D.00338 Station DAS Channel 00338, Iceland](https://geofon.gfz.de/fdsnws/station/1/query?network=1D&station=00338&level=station&format=text) · geofon.gfz.de · 2026-12-26

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: csv 52,881, json 41,792, xml 2,263, geojson 1,340, gbfs 4.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
