# Données et code — papier météo (décembre 2026)

Matériel de reproduction de l'étude « Inefficience mesurable mais non monétisable :
calibration EMOS multi-modèles et microstructure des marchés météo de prévision ».

## Fichiers

- `weather-climat.json.gz` (452 Ko décompressé ~9 Mo) — archive été boréal 18/06 → 17/09/2026 :
  27 048 lignes ville × date × modèle × kind (icon_seamless, ecmwf_ifs025, gfs_seamless),
  prévisions déterministes historical-forecast-api Open-Meteo, observations METAR IEM,
  covariables ERA5 (nébulosité, vent, sol). Convention : errC = obsC − fcC.
- `weather-climat-arome.json.gz` — extension AROME-HD 1,3 km, 1 104 lignes, 6 villes européennes,
  même fenêtre et conventions (genuine-ness vérifiée par test d'identité — voir papier §4.6).
- `weather-winter-rrfs.json.gz` — corpus hiver 13/11 → 13/12/2026, 2 880 lignes,
  12 villes américaines × 4 modèles dont ncep_rrfs_conus, même pipeline.
- `weather-paper-code.zip` — scripts d'analyse versionnés (calibration EMOS, inférence bootstrap,
  mécanismes fixed-effects, extension mailles fines, pipeline PDF).

## Sources brutes (toutes publiques et gratuites)

- historical-forecast-api.open-meteo.com — prévisions déterministes archivées par modèle
- archive-api.open-meteo.com — covariables ERA5
- mesonet.agron.iastate.edu (IEM) — observations METAR
- ensemble-api.open-meteo.com — membres d'ensemble en direct
- carnets publics Polymarket CLOB — microstructure

Contact : contact@anoxir.io
