# Ontrouw — fotoreeks voor imaginelife.biz

Instructies voor Claude Code. Eigenaar: Hajo Theunissen (communiceert in het Nederlands).

## Wat dit is

Een kant-en-klare statische website: een reeks van 20 AI-portretten (Midjourney) met de titel *Ontrouw*.
De site moet een toevoeging worden aan **imaginelife.biz**, dat in **Wix** draait.

- `index.html` — de hele site in één bestand (HTML, CSS en JavaScript). Er is geen bouwstap en er zijn geen afhankelijkheden, behalve Google Fonts (Newsreader en IBM Plex Mono).
- `img/01.jpg` t/m `img/20.jpg` — de portretten, in de volgorde van de reeks.

## Hoe de site werkt

- **Landingspagina** (donker): een strook met de 20 portretten in zwart-wit, de titel, een korte tekst en de knop "Begin de reeks".
- **Portretpagina's** (wit): `#/1` t/m `#/20`, met de knoppen Vorige en Volgende. De pijltjestoetsen werken ook.
- **Galerij**: `#/galerij`. Die is pas bereikbaar vanaf de portretpagina's, niet vanaf de landingspagina. Dat is bewust: de bezoeker moet eerst de reis langs de grote portretten maken.
- **Drie talen**: NL, EN en FR, met knoppen rechtsboven. De taal kan ook via `?lang=en` of `?lang=fr` worden gekozen. De gekozen taal wordt onthouden in localStorage.
- Alle teksten en titels staan in het object `TXT` in `index.html`. De volgorde en nummering van de reeks staan in `SERIES`.

## Lokaal bekijken

```
cd ontrouw
python3 -m http.server 8000
# open http://localhost:8000
```

## Online zetten — eerst met Hajo afstemmen

Het is nog **niet besloten** waar de site komt te staan. Vraag dit aan Hajo voordat je iets publiceert. Mogelijkheden:

1. **GitHub Pages.** Hajo heeft al een GitHub Pages-site (`hajotheunissen.github.io/gedichten`). Deze map kan op dezelfde manier als eigen repository of submap worden gepubliceerd. Daarna kan in Wix een menu-item of knop naar die URL linken.
2. **Subdomein**, bijvoorbeeld `ontrouw.imaginelife.biz`, dat naar GitHub Pages, Netlify of Cloudflare Pages wijst. Dat vraagt een DNS-instelling bij de partij waar het domein van imaginelife.biz beheerd wordt. Vraag Hajo waar dat is.
3. **Binnen Wix.** Wix kan geen statische map hosten. Je kunt de site wel extern hosten (optie 1 of 2) en in Wix via een *Embed / iFrame*-element tonen. Dat kan nadelen hebben voor de schermhoogte en het scrollen op mobiel, dus een directe link heeft de voorkeur.

Vraag altijd toestemming voordat je iets publiek maakt, een repository aanmaakt of DNS wijzigt.

## Openstaande punten

- **Drie portretten zijn tijdelijk.** Ze zijn uitgesneden uit schermafbeeldingen, omdat de originelen nog niet zijn aangeleverd: `img/01.jpg` (dame met bril en strepen licht, het beeld is bovenaan afgesneden), `img/02.jpg` (het geschilderd ogende portret) en `img/20.jpg` (de vrouw in de groene trui). Vervang ze door de originele Midjourney-bestanden als Hajo die levert, en houd de bestandsnamen gelijk.
- **De Franse vertaling** is door Claude gemaakt. Hajo heeft aangegeven die over te nemen.
- **Social preview**: `og:image` verwijst nu relatief naar `img/01.jpg`. Maak daar een absolute URL van zodra het definitieve adres bekend is.
