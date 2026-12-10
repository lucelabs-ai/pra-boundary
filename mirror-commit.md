# The mirror commit the owner makes (D1)

The architecture owner role makes this commit by hand, in the repository that already holds the Prà boundary copy (`<owner>/pra-boundary`). No agent pushes it. After it, `FARMED_MIRROR_COMMIT` in `src/research_agent/research_runs/structured_reader.py` takes the new commit's 40-character ID by a reviewed code change, and the dev `fetch settings` name the exact path (production-readiness row 2.16; runbook step 2.9). Until then the constant is forty zeros and every fetch of the address fails, so `research` prints `farmed: not read (fetch failed)` and records the series claim alone (AC-0009).

## The two files

The commit adds exactly two files at the repository root:

| File | Content |
| --- | --- |
| `UsoDelSuolo2025_Pra.geojson` | The 10 December 2026 download, byte for byte: 2,181,649 bytes, SHA-256 `ecc6465838b3ad59e882dae9dac604b328b07a717f397451472399e6627bddae`. Do not reformat, re-encode or trim it: `farmed_polygons` refuses any other SHA-256 before it parses a byte. |
| `README.md` | The text below, unchanged. |

Check the file before the commit:

```bash
sha256sum UsoDelSuolo2025_Pra.geojson   # must print ecc6465838b3ad59e882dae9dac604b328b07a717f397451472399e6627bddae
wc -c UsoDelSuolo2025_Pra.geojson       # must print 2181649
```

Commit nothing else: not the ISO metadata record (it holds contact emails), not a script, not a second download. A second download never has the same SHA-256, because the response carries the moment of the request.

## README.md

```markdown
# Uso del Suolo della Regione Liguria, ed. 2025: the Prà extract

`UsoDelSuolo2025_Pra.geojson` is an unchanged copy of one response of the Regione Liguria
WFS service for the layer `M2660:L10449` ("Uso del Suolo della Regione Liguria sc. 1:10000 -
ed. 2025"), downloaded on 10 December 2026.

The request:

    https://geoservizi.regione.liguria.it/geoserver/M2660/wfs?service=WFS&version=1.1.0
      &request=GetFeature&typeName=M2660:L10449&srsName=EPSG:4326
      &bbox=8.76087,44.42396,8.8062,44.49791,EPSG:4326&outputFormat=application/json

The response is a GeoJSON FeatureCollection in EPSG:4326, longitude then latitude:
2,181,649 bytes, SHA-256
ecc6465838b3ad59e882dae9dac604b328b07a717f397451472399e6627bddae.
It is kept byte for byte; nothing was edited or removed.

Licence: Creative Commons Attribution 4.0 International (CC BY 4.0),
https://creativecommons.org/licenses/by/4.0/

Attribution: Regione Liguria, "Uso del Suolo della Regione Liguria sc. 1:10000 - ed. 2025"
(WFS layer M2660:L10449), downloaded 10 December 2026. The copy is unchanged.
```

## What the owner records

In `notes/verification-ledger.md`: the commit ID, the date, and the two check results above. Never a personal name, email or token.
