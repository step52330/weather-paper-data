# When physics meets the market — open data & code

**Quand la physique rencontre le marché** — données, code et papier en accès libre de l'étude
« prévision physique des températures vs marchés de prédiction » (décembre 2026, 49 villes).

> Chaque jour, des milliers de personnes parient de l'argent réel sur la température qu'il fera
> demain dans 49 grandes villes. Nous avons construit un système de prévision physique de pointe
> et posé une question simple : **la science peut-elle battre la foule ?**

---

## En bref · In brief

**FR** — La réponse est oui — un peu, et seulement la nuit. Le marché est redoutablement efficace
sur les maximas du jour, mais approximatif sur les minimas nocturnes, là où personne ne veille.
Notre modèle y trouve un avantage réel. Pourtant cet avantage est **impossible à encaisser** :
le coût des échanges et la mécanique du carnet d'ordres — on vous remplit précisément quand vous
avez tort — absorbent tout. Le prix affiché est le prix honnête de l'incertitude.
Au passage, la physique des villes se révèle dans les erreurs des modèles eux-mêmes : îlots de
chaleur urbains et inversions nocturnes laissent des signatures mesurables — et contre l'intuition,
les modèles à mailles très fines ne prévoient pas mieux les extrêmes que les modèles globaux.

**EN** — The answer is yes — a little, and only at night. The market is ruthlessly efficient on
daytime highs but approximate on nighttime lows, when nobody keeps watch. Our model finds a real
edge there. Yet that edge is **impossible to pocket**: trading costs and order-book mechanics —
you get filled precisely when you are wrong — absorb everything. The quoted price is the honest
price of uncertainty. Along the way, the physics of cities reveals itself inside the models' own
errors — and, defying intuition, very fine-mesh models do not beat global ones on extremes.

## Résultats clés · Key results

| Résultat · Result | Mesure · Measure |
|---|---|
| Calibration EMOS multi-modèles (GFS/ECMWF/ICON) | comble 72 % du déficit brut — Brier 0,886 → 0,723 vs marché 0,659 ; couverture PI 90 % : 53 % → 88 % |
| Asymétrie d'efficience jour/nuit | maximas : marché +0,128 Brier IC95 [+0,109 ; +0,147] ; minimas : modèle −0,018 [−0,056 ; +0,021] |
| Mécanisme microclimatique (fixed effects, 27 048 couples, 92 j) | signature vent × biais r = −0,354, p ≈ 0,013 — signes opposés cuvettes/îlots |
| Mailles fines (AROME-HD 1,3 km, RRFS 3 km) vs globaux | défaite solo significative, répliquée deux saisons ; valeur en blend instable |
| Timing de la price discovery × géographie des écarts | r = +0,776, p < 0,001 (26 villes, trades live) — places financières : trading terminé la veille (médiane 11,8 h avant l'aube) ; villes modèle-gagne : marché de nowcasting (médiane 1,5 h) — l'attention nocturne naïve réfutée |
| Sélection adverse à l'exécution passive | winrate fills 8,5 % vs non-fills 45,1 % — le fill est l'événement adverse |
| Monétisabilité | nulle en passif ; la winrate réelle tombe *à l'intérieur* du spread |

Protocole anti-HARKing : hypothèses pré-enregistrées, registre public des comparaisons,
validation walk-forward strictement causale, période réservée scellée. Détails complets
(chaîne de calibration, métrologie des stations de résolution, microstructure d'exécution)
dans les PDF ci-dessous.

## Contenu du dépôt · Repository contents

| Fichier | Description |
|---|---|
| `weather-paper-FR-2026-12.pdf` | Le papier complet — français, 40 pages, 14 figures |
| `weather-paper-EN-2026-12.pdf` | The full paper — English, 38 pages, 14 figures |
| `weather-climat.json.gz` | Corpus principal — 27 048 couples ville-jour-modèle, 92 j d'été : prévisions GFS/ECMWF/ICON, observations METAR, covariables ERA5. Convention `errC = obsC − fcC` |
| `weather-climat-arome.json.gz` | Extension maille fine — AROME-HD 1,3 km, 6 villes européennes, mêmes 92 jours |
| `weather-winter-rrfs.json.gz` | Corpus hiver — 12 villes US × 31 j, 4 modèles + RRFS 3 km |
| `weather-paper-code.zip` | Scripts d'analyse versionnés (Python/TypeScript) — reproduction des tableaux et figures |

## Sources brutes — toutes publiques et gratuites

- `historical-forecast-api.open-meteo.com` — prévisions déterministes archivées par modèle
- `archive-api.open-meteo.com` — covariables ERA5
- `mesonet.agron.iastate.edu` (IEM) — observations METAR
- `ensemble-api.open-meteo.com` — membres d'ensemble en direct
- carnets publics Polymarket CLOB — microstructure

⚠️ Piège documenté (§4.6 du papier) : dans l'API historique Open-Meteo, HRRR est un fallback
silencieux de GFS et RRFS n'est genuin que depuis novembre 2026 — tester l'identité des séries
(comparaison heure par heure au global) avant tout usage.

## Miroir · Mirror

Version navigable avec présentation : <https://anoxir.io/data/weather-paper/index.html>

## Licence et citation

Réutilisation libre avec citation — CC-BY-4.0. Déclaration d'assistance : l'analyse statistique,
la rédaction et les figures ont été assistées par un agent d'IA (Devin, Cognition) sous direction
humaine ; le pré-enregistrement, les choix méthodologiques et la validation finale relèvent de
l'auteur. Contact : via <https://anoxir.io/>
