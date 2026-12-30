<p align="center"><img src="assets/banner.svg" width="100%" alt="geoservicos.ibge.gov.br: 10,417 API endpoints for AI agents. agentpopulation.com."></p>

# geoservicos.ibge.gov.br API endpoints

**10,417 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/geoservicos_ibge_gov_br_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 10,417.

Selection rule: rows of one service, `geoservicos.ibge.gov.br` (https://geoservicos.ibge.gov.br); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-25 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/geoservicos_ibge_gov_br_API_Endpoints_AgentPopulation_part01.csv.gz` | 10,417 |
| `data/geoservicos_ibge_gov_br_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/geoservicos_ibge_gov_br_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| geoservicos.ibge.gov.br | geoservicos.ibge.gov.br | 10,417 |

## Examples

- [Base Cont&\#237;nua de Geologia do Brasil](https://geoservicos.ibge.gov.br/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=BDIA%3Ageol_area&count=5&outputFormat=application%2Fjson) · geoservicos.ibge.gov.br · 2026-12-25
- [bc25\_sc\_2020 Obra De Arte Viaria (Ponto)](https://geoservicos.ibge.gov.br/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=CCAR%3Abc25_sc_2020_Obra_De_Arte_Viaria_P&count=5&outputFormat=application%2Fjson) · geoservicos.ibge.gov.br · 2026-12-25
- [CGEO:andb2022\_ct20102](https://geoservicos.ibge.gov.br/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=CGEO%3Aandb2022_ct20102&count=5&outputFormat=application%2Fjson) · geoservicos.ibge.gov.br · 2026-12-25
- [CGEO:ANMS2010\_07\_fabricacao\_alcool\_2007](https://geoservicos.ibge.gov.br/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=CGEO%3AANMS2010_07_fabricacao_alcool_2007&count=5&outputFormat=application%2Fjson) · geoservicos.ibge.gov.br · 2026-12-25
- [CGEO:pib2017\_regiaorural\_pontos\_var19](https://geoservicos.ibge.gov.br/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=CGEO%3Apib2017_regiaorural_pontos_var19&count=5&outputFormat=application%2Fjson) · geoservicos.ibge.gov.br · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: geojson 10,417.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
