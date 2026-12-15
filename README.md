# OLV BaO – Tienen

Statische schoolsite van **OLV BaO – Tienen** (Rijschoolstraat 2, 3300 Tienen), een school van
scholengroep Aura Scholen. Acht pagina's, geen build-stap, geen externe requests bij het laden:
de map kan als geheel op shared hosting.

## Bestandsstructuur

```
index.html  onze-school.html  team.html  onderwijsaanbod.html
praktisch.html  inschrijven.html  documenten.html  contact.html
assets/
├── css/aura-base.css   het designsysteem (niet aanpassen, zie hieronder)
├── css/school.css      enkel de verschillen met de basis
├── js/aura.js          menu, tabs, scroll-reveal, jaartal
├── fonts/              Open Sans, zelf gehost
├── img/                logo's (kleur/wit/mono), favicon-set, scheurranden,
│                       foto-applausdag.jpg, foto-school.jpg, kaart.jpg
└── docs/               zeven pdf's (schoolreglement, visies, beleid, kalenders)
```


## Inschrijven als eigen pagina (27-10-2026)

De inschrijfsectie is uit `contact.html` gehaald en werd een eigen pagina `inschrijven.html`,
zoals bij de andere scholen van de groep: de pagina met het meeste zoekverkeer hoort een eigen
URL te hebben, en `seo.py` verwacht ze ook in de paginaset. De hoofdnavigatie draagt zeven
items (Home · Onze school · Team · Onderwijsaanbod · Praktisch · Inschrijven · Contact);
`documenten.html` staat in de footer, zodat de nav niet overloopt.

## Tokens

Kleuren, schaduwen, radii en maten staan als CSS-variabelen bovenaan `assets/css/aura-base.css`
(`--oranje`, `--bruin`, `--paars`, `--r-md`, `--max`, …). Wijzig het systeem in
`~/brand/aura-scholen/web/` en kopieer daarna; pas de kopie in deze site nooit aan.

## Waar de inhoud vandaan komt

- De oude WordPress-site (via de REST API opgehaald): team, onze school, onderwijsaanbod,
  praktisch en contact.
- **De Wegwijs 2026-2027** (schoolreglement): autoritatief voor data, vrije dagen, bijdragelijst
  en instapdata.
- De pdf's bij de Wegwijs (schoolvisie, zorgvisie, huiswerkbeleid, leerlijn, fruitkalender,
  Klavertje-Vier-jaarplanning).
- De canonieke scholenlijst van Aura Scholen voor schoolnaam en mailboxen.
- `assets/img/kaart.jpg`: OpenStreetMap-tiles (zoom 17), coördinaten via Nominatim.

## Bewust niet overgenomen

- De merknaam **VIA** en de paginatitel "Basisschool Onze-Lieve-Vrouw Tienen": de school heet
  nu OLV BaO – Tienen.
- Het oude **u**-taalgebruik: de hele site is je/jij.
- De Gimme-link staat als gewone link, niet als insluiting; de padlet is niet gelinkt omdat de
  oude site enkel een QR-afbeelding had.
- BTW-, RPR-, KBO- en instellingsnummers en een `footer-legal`-regel.
- Statuslabels bij datums ("voorbij", "verlopen").

## Checklist vóór publicatie

1. Draai `check_site.py` op de map: geen ontbrekende bestanden, gebroken ankers of tag-problemen.
2. Controleer `grep -n '{[a-zA-Z_]' *.html`: geen overgebleven plaatshouders.
3. Bekijk elke pagina op 1440 en 390 px en klik het menu door.
4. Controleer de kaart: Nominatim kende alleen de straat, niet huisnummer 2; zet de markering
   eventueel op het gebouw.
5. Zoek de padlet-link bij de school en voeg die toe op `praktisch.html#communicatie`.
6. Bevestig de schrijfwijze van de teamnamen met de school (bv. Lori Vangoidsenhoven).
7. Voeg canonical-URL's, Open Graph-afbeelding, JSON-LD, `sitemap.xml`, `robots.txt`, `llms.txt`
   en `404.html` toe zodra het domein vaststaat (die ontbreken nu bewust).
8. Controleer de vakantiedata nog eens tegen de Wegwijs (de school noteert vakanties vanaf de zaterdag,
   de site toont maandag t/m zondag).
9. Test de pdf-links en de mailto-links (`olv@`, `directie.olv@`, de twee zorgcoördinatoren).

## Het klavertje vier als beeld

Het huismerk staat twee keer op de site: in de kaart "Ons huismerk: het klavertje vier" op de
homepage en als plaat tussen de kop en de vijf pijlerkaarten op `onze-school.html`. Beide
gebruiken `assets/img/klavertje-vier.webp` (700×833, 108 kB, transparante achtergrond).

De illustratie is aangeleverd door de merkeigenaar (AI-gegenereerd, goedgekeurd als huisstijlbeeld)
en verving op 28-10-2026 een zelfgetekende SVG van vier platte blaadjes. Ze toont de vier blaadjes
met inktlijnen, een getekend steeltje en een kind op een schommel — dat laatste verwijst naar
"elk kind voelt zich thuis", niet naar een extra pijler. De vijf pijlers blijven dus: vier blaadjes
en het steeltje.

De crème achtergrond van het bronbestand is weggeknipt met een alfakanaal, zodat de illustratie op
de warme kaart én op wit staat zonder zichtbare rand. Wie een nieuwe versie aanlevert: 2400 px
breed of meer, effen achtergrond, en dan opnieuw keyen op die achtergrondkleur.

## Foto's

Alle beelden komen uit de mediatheek van de oude WordPress-site (`/wp-json/wp/v2/media`),
dus het zijn foto's die de school zelf al publiceert. Er is niets bijgekocht of gegenereerd.

| bestand | waar | wat |
|---|---|---|
| `school-poort.jpg` (1150×920) | hero homepage | het gebouw met de groene poort en de roze octopuspaal, van op de Rijschoolstraat |
| `school-speelplaats.jpg` (1000×751) | fotoband homepage | de speelplaats van boven, met de twee velden |
| `school-fietsen.jpg` (900×676) | fotoband homepage | de fietsen bij de muurschildering |
| `foto-applausdag.jpg` (1024×684) | fotoband homepage | Nationale Applausdag voor fietsers en stappers |
| `team-2026-2027.jpg` (1600×846) | teampagina, bovenaan | de volledige ploeg, schooljaar 2026-2027 |
| `team-co-teach.jpg` (1000×689) | teampagina, onderaan | het co-teachteam |
| `team/<slug>.jpg` (400×500) | teampagina | 42 portretten, telkens 4:5 tegen dezelfde kleurige muur |
| `uitstap-bosklassen.jpg` (1000×666) | onderwijsaanbod | bosklassen, kinderen van ver in het bos |

De portretten zijn gecropt naar 4:5 met de gezichten in het midden, verkleind naar 400×500 en
op q72 gecomprimeerd (gemiddeld 39 kB). Alle foto's buiten de hero hebben `loading="lazy"` en
expliciete `width`/`height`, zodat de pagina niet verspringt tijdens het laden. De teampagina
weegt daardoor in één keer ~1,7 MB aan portretten, maar laadt er bij het openen maar een stuk
of acht.

Twee dingen om te weten:

- De **teamfoto is van schooljaar 2026-2027** en toont 42 mensen. Nieuwe medewerkers of
  vertrekkers vragen dus een nieuwe foto, niet alleen een nieuwe regel tekst.
- De **fotoband** op de homepage toont drie eigen beelden; de oude site had er geen enkele
  samenhangende fotoset. Wil je meer sfeerbeelden, dan is een fotoshoot de logische volgende
  stap — de bestanden uit de mediatheek zijn dikwijls 768 px breed en halen geen 1440 px.
