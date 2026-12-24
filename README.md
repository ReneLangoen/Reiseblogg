# Thea og Renés reiseblogg

Kildekode for [theaogrene.no](https://theaogrene.no) — en statisk reiseblogg bygget med
[Jekyll](https://jekyllrb.com/), med ukentlige innlegg, et interaktivt kart over ruten og et
bildegalleri. Publiseres via GitHub Pages på egendefinert domene (se `CNAME`).

## Kom i gang lokalt

Krever Ruby og Bundler (`gem install bundler`).

```bash
bundle install
./scripts/serve-local.sh   # http://127.0.0.1:4000, med live reload
```

Kun bygging, uten server:

```bash
./scripts/build-local.sh   # bygger til _site/
```

Begge kjører med `_config_dev.yml` i tillegg til `_config.yml`, som fjerner `baseurl` lokalt.

## Struktur

```
_posts/         Ukentlige innlegg (Markdown + frontmatter)
_data/map.yml   Lokasjoner og ruter som driver kartsiden
_data/vurderinger.yml  Personlige landvurderinger som vises på vurderingssiden
_includes/      Delte HTML-fragmenter (header, footer)
_layouts/       Sidemaler
assets/         CSS/JS og delte bilder
pictures/       Bilder til innlegg, én mappe per uke (week-1, week-2, ...)
scripts/        Vedlikeholdsverktøy for innhold/kartdata (ikke del av nettstedet)
_private/       Lokale, ikke-versjonerte data og skript (holdes utenfor git og bygget)
```

`scripts/`, `tests/` og `cache/` er lagt til i `exclude:` i `_config.yml` og havner derfor aldri i
`_site/` eller på det publiserte nettstedet.

## Legge til et nytt ukesinnlegg

1. Opprett `_posts/YYYY-MM-DD-uke_N_sted.md` etter mønsteret i eksisterende innlegg.
2. Legg bilder i `pictures/week-N/` og referer til dem som `/pictures/week-N/bilde.jpg`.
  Du kan automatisk legge nye bilder til i innleggets `images`-liste:

  ```bash
  python3 scripts/add_photos.py
  ```

  Scriptet spør etter post, bildemappe, by og land. Du kan også oppgi alle fire
  argumentene direkte hvis du ønsker:

  ```bash
  python3 scripts/add_photos.py _posts/2026-09-25-uke_1_bangkok.md pictures/week-1 Bangkok Thailand
  ```

  JPEG-bilder i mappen komprimeres til maks 1920 piksler på lengste side og
  kvalitet 60; originalen erstattes bare hvis resultatet er mindre. Andre formater
  endres ikke. Ta vare på originalene utenfor nettstedet. Bildene sorteres etter
  opptakstidspunkt fra EXIF-metadata, med eldste bilde øverst.
  Bilder uten lesbart opptakstidspunkt legges til slutt med en advarsel.
  Filnavnet brukes som `id`, bildeteksten blir tom, og by/land hentes fra de siste
  argumentene. Kommandoen krever `exiftool`, er trygg å kjøre flere ganger og legger bare
  til nye filer. Galleriet og lysboksen bruker bildene direkte. Velger man «Alle
  uker», kan dette bruke mye mobildata.

  Skriptet krever `Pillow` for JPEG-komprimering og `exiftool` for sortering etter opptakstid.

3. Legg til lokasjon og rute i `_data/map.yml`, se under.

Emoji kan skrives med GitHub-syntaks i innlegg, for eksempel `:disappointed:`.

## Kartdata (`_data/map.yml`)

`kart.md` leser `site.data.map` og tegner kartet klient-side.
Markører som ligger nær hverandre, grupperes etter zoomnivå. Gruppen plasseres i
gjennomsnittet av markørenes posisjoner på kartet og blir større jo flere den inneholder.

- `locations`: `id`, `label`, `lat`, `lng`, valgfritt `country`. `ghost: true` registrerer et
  sted i statistikken uten å vise det som markør på kartet.
- `routes`: `from`/`to` (location-id), `mode` (`Fly`, `Bil`, `Tog`, ...) og `distance_km`.

Legg til lokasjoner/ruter med riktig format via:

```bash
./scripts/add_location.py "Oslo" "Norway"   # geokoder automatisk og legger til
./scripts/add_location.py --list            # list lagrede lokasjoner
./scripts/add_route.py                     # legg til rute mellom eksisterende lokasjoner
```

Skriptet spør interaktivt om en rute fra forrige lokasjon, inkludert mellomstopp
(`ghost`-lokasjoner). Sett gjerne `NOMINATIM_EMAIL` i miljøet før bruk, slik at
geokodingsoppslag mot OpenStreetMap Nominatim identifiserer seg riktig.

Ukeinnlegg kan angi `walking_distance_km` i front matter, for eksempel
`walking_distance_km: "42,5"`. Verdien må stå i anførselstegn når du bruker
desimalkomma. Distanse gått vises sammen med dato, sted og uke i innlegget og i
forhåndsvisningen på forsiden. Ukesdistansene summeres på statistikksiden og tas
med i totaldistansen.

`scripts/compute_route_distances.py` fyller inn manglende `distance_km` på eksisterende
ruter. `scripts/compute_train_distance.py` estimerer togavstand via OSM-jernbanedata
(krever `osmnx`).

Tog-, bil-, buss- og scooterruter lagres i `_data/route_paths.yml` når de legges til.
Bil, buss og scooter bruker kjøreruter fra OSRM; disse er estimater, ikke nødvendigvis den
faktiske reiseruten. Kjøreruter lagres separat for hver kjøreretning.
Fly- og båtruter tegnes lokalt som geodetiske linjer når ingen egne rutepunkter er
angitt. Kartet kontakter ikke en rutetjeneste ved visning, men selve kartlaget
krever fortsatt nett.

For å hente manglende bil-, buss- og scooterruter på nytt (krever nett):

```bash
python3 scripts/cache_road_routes.py
```

Kommandoen beholder lagrede avstander og ruter, og rapporterer eventuelle feil.
Legg både `_data/map.yml` og `_data/route_paths.yml` i git etter endringer.

## Vurderinger

`vurderinger.md` viser landvurderingene som ligger i `_data/vurderinger.yml`. Hvert land kan ha
`country`, `summary`, `days`, `cities`, én generell `comment` og en liste `categories`.
Flagget slås opp fra det norske landnavnet i `_data/landflagg.json`. Hvis et landnavn mangler,
kan det legges til der med små bokstaver og flaggemoji.
Bruk `positive` og `negative` til opptil tre stikkord hver; la feltene være tomme til de er
klare. Hver kategori har `name` og valgfri `score` (terningkast 1–6). Totalscoren beregnes som
gjennomsnittet av kategoriene som har score, avrundet til én desimal. Kategoriene kan blant
annet være aktiviteter, trafikk og framkommelighet, prisgunstighet, renslighet, gjestfrihet,
inntrykk og infrastruktur.

## Nyhetsbrev

Påmeldingsskjemaet i footeren sender e-postadresser til en Google Apps Script-webapp,
som lagrer dem i Google Sheets. Webappen må være distribuert med tilgang for alle
og kjøres som eieren av regnearket. Selve skriptet og regnearket vedlikeholdes
utenfor dette repoet.

## Feilsøking

- Ugyldig `_data/map.yml`: sjekk at `lat`/`lng` er tall og at YAML-strukturen er gyldig.
- 403/429 fra Nominatim: sett `NOMINATIM_EMAIL` og unngå hyppige forespørsler.
- Liquid-feil ved bygg: `bundle exec jekyll build --trace` gir full stacktrace.
