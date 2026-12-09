# CLAUDE.md — Bouwopdracht website Van Duren Indoor Padel Centrum

> Dit bestand is de **enige bron van waarheid** voor de bouw van de nieuwe website.
> Claude Code leest dit bestand automatisch bij elke sessie zolang het in de root van
> de projectmap staat. Wijk hier niet van af zonder dat de wijziging eerst in dit
> bestand is vastgelegd.
>
> Laatst bijgewerkt: 9 december 2026 (v19 — makersvermelding Mr Hostly in de footer)
> Opdrachtgever: Mitch Bastiaans (Mr Hostly) · Klant: Martin & Bennet van Duren

---

## 0. Hoe je als agent te werk gaat

1. **Lees eerst `docs/feedback-eigenaren.md`** (de letterlijke wensen van Bennet &
   Martin). Dit bestand is de vertaling daarvan naar bouwinstructies; bij twijfel
   wint de letterlijke feedback.
2. **Bouw in fases** (zie §10). Lever elke fase apart op en wacht op akkoord.
   Bouw niet de hele site in één keer.
3. **Verzin geen content.** Alles wat je niet zeker weet komt uit §11 (open punten)
   en zet je in de code als `<!-- TODO: … -->` plus een regel in `docs/OPEN.md`.
   Placeholder-content die er echt uitziet is verboden — dat is precies hoe de
   vorige versie met een nep-KvK-nummer en verzonnen toernooidata live dreigde te gaan.
4. **Elke commit is klein en beschrijft één ding.** Nederlands commit-bericht.
5. **Na elke fase:** draai de checklist uit §9 en rapporteer wat faalt.

---

## 1. Wat we bouwen en waarom

Een nieuwe publieke website voor het padelcentrum van Martin en Bennet van Duren in
Son en Breugel. Er staat al een prototype (`03 — Website Bestanden/site/`) én een
live site op `indoorpadelcentrum.nl`. Beide worden **niet verbouwd maar opnieuw
opgebouwd**; teksten, tarieven en foto's worden hergebruikt, de code niet.

**Het doel van de site in één zin:** zoveel mogelijk boekingen en aanvragen
afhandelen zónder dat Martin of Bennet een mail hoeven te beantwoorden.

Dat is de meetlat. Elke keuze in het ontwerp beantwoord je met: *scheelt dit
mailverkeer, of veroorzaakt het juist mailverkeer?*

**Succesmaatstaven (na 3 maanden live):**

| Maatstaf | Nu | Doel |
|---|---|---|
| Aanvragen die binnenkomen als volledig ingevuld formulier i.p.v. losse mail | 0% | > 80% |
| Gemiddeld aantal mails heen-en-weer per clinic-aanvraag | 4–6 | ≤ 1 |
| Lighthouse Performance (mobiel) | onbekend | ≥ 90 |
| Vindbaarheid op "padelbaan huren Son" / "indoor padel Eindhoven" | onbekend | pagina 1 |

---

## 2. Vaste beslissingen (niet meer ter discussie)

| # | Beslissing | Toelichting |
|---|---|---|
| B1 | **Alleen Nederlands in v1.** EN/ES later. | Architectuur wordt wél nu al meertalig-klaar gemaakt (§4). |
| B2 | **Opnieuw bouwen**, content en tarieven uit de bestaande sites hergebruiken. | De feedback raakt navigatie, kleuren, informatiearchitectuur én contentstructuur. |
| B3 | **Aanvragen lopen via een formulier met doorvraagstappen**, niet via `mailto:`. | Zie §6. Backend: Netlify Forms. Geen eigen server. |
| B4 | **Twee namen, strikt gescheiden.** Bedrijf = *Van Duren Indoor Padel Centrum*. Lesprogramma = *Padel Academy van Duren*. | Akkoord eigenaren. Onderbouwing en schrijfregels in §3. |
| B5 | **Geen groen/lime meer.** Palet komt uit het logo én uit de hal. | Zie §5. |
| B6 | **Nieuwsbrief verdwijnt volledig** — pagina, footerblok, alle links. | Expliciete wens eigenaren. |
| B7 | **Geen CMS, wél een redactiebron voor de agenda.** De evenementenagenda komt uit een Google Sheet die Bennet zelf bijhoudt; al het andere staat in bestanden in de repo. | Zie §4.3. Vier tot tien evenementen per jaar rechtvaardigen geen admin-paneel. |
| B8 | **Lessen: alle drie de lesvormen lopen via het aanvraagformulier.** *HERZIEN 26 november 2026 (eigenaren via Mitch):* ook de groepsles, met de vraag met hoeveel personen je al bent (1–4). Was: groepsles via Playtomic. | Eén trechter voor alle lessen; de aanvrager zegt meteen of hij al een groep heeft. Zie §6.3. |

---

## 3. Merk, naam en schrijfwijze

Bennet & Martin twijfelden tussen drie namen en vroegen om SEO-onderzoek. De
uitkomst is geen keuze tussen de drie maar een splitsing, en die is akkoord:

| Wat | Naam | Waar |
|---|---|---|
| Het bedrijf | **Van Duren Indoor Padel Centrum** | `<title>`, header-wordmark, footer, schema.org, alle externe vermeldingen |
| Het lesprogramma | **Padel Academy van Duren** | Uitsluitend op `/lessen` en in les-gerelateerde CTA's |

**Waarom het bedrijf "Indoor Padel Centrum" heet:**

1. **Die naam draagt de vindbaarheid.** Domein `indoorpadelcentrum.nl`, e-mailadres
   `vanduren@indoorpadelcentrum.nl`, Playtomic-slug `van-duren-indoor-padel-centrum`,
   Facebook "Van Duren indoor padelcentrum", KvK "Van Duren indoor padel centrum BV",
   plus padelgids.nl, padelguide.eu, actu-padel.com en uitjesenactiviteiten.nl. Voor
   lokale SEO telt NAP-consistentie (Name, Address, Phone) over al die vermeldingen
   zwaar mee.
2. **Zoekintentie zit in "indoor padel", niet in "academy".** Mensen zoeken op
   `padelbaan huren`, `indoor padel [plaats]`, `padel Son en Breugel`. "Academy" is
   een merkwoord zonder zoekvolume.
3. **Het beschrijft de hoofdomzet.** Baanhuur, niet lessen.

**Nuance, eerlijk gehouden:** de huidige *eigen* website presenteert zich wél als
"Padel Academy van Duren", en in de hal hangt het bord "PADEL ACADEMY VAN DUREN —
powered by Babolat". Online is het beeld dus niet zo eenduidig als de directory-lijst
suggereert. Precies daarom de splitsing hierboven: het bord hangt boven de lesbanen
en klopt daar, en de commerciële naam waar de eigenaren aan hechten voor het
verkopen van lessen blijft in stand — zonder de vindbaarheid van de baanhuur op te
offeren.

**Schrijfregels (hard, controleerbaar met grep):**

- Bedrijfsnaam altijd voluit: `Van Duren Indoor Padel Centrum`.
  Niet "vanDuren", niet "Padel Centrum van Duren", niet "Indoorpadel Centrum".
- Lesprogramma altijd: `Padel Academy van Duren` — in die woordvolgorde, "van" klein.
  Niet "Van Duren Padel Academy".
- `Padel Academy` mag alleen voorkomen in `src/content/nl/lessen.*` en
  `src/content/nl/jeugd.*`, en in het navigatielabel van `/lessen`. Nergens anders
  in `src/`. **Verruimd op 15 september 2026:** `/jeugd` is het lesprogramma voor
  kinderen en valt onder dezelfde uitzondering als `/lessen` — de reden voor deze
  regel is dat de bedrijfsnaam de vindbaarheid draagt, en dat geldt daar net zo
  goed. Harde voorwaarde: op `/jeugd` staat de naam **uitsluitend in lopende
  tekst**. Niet in de `h1`, niet in `metaTitle`, niet in het navigatielabel — die
  drie dragen de zoekterm en de bedrijfsnaam. Het navigatielabel is `Jeugd`.
- Header-wordmark: **Van Duren** groot, **Indoor Padel Centrum** klein eronder.
  **HERZIEN 1 oktober 2026 (Mitch, op verzoek van de klant):** in de header en de
  footer staat het Padel Academy-logo (het enige logobestand dat bestaat), op een
  wit vlak omdat het blauwe en zwarte delen heeft. Dit is een bewuste afwijking van
  de regel hierboven en van punt 6 van 24 september: het logo draagt de naam van het
  lesprogramma, niet de bedrijfsnaam. De `alt`-tekst staat in `bedrijf.json` onder
  `logo` en is de **derde uitzondering** op de grep-regel, naast `lessen.*` en
  `jeugd.*` (plus het navigatielabel) — tot het nieuwe logo er is (bevestigd
  6 oktober 2026, B12). Naast het logo staat de bedrijfsnaam als tekst: zichtbaar
  vanaf 1024 px, daaronder alleen voor schermlezers. Het logo komt niet in
  schema.org `logo` en niet als `og:image`; `og:image` is de heroposter. De bedrijfsnaam blijft in `<title>`, footer-tekst
  en schema.org. **Favicon sinds 21 oktober 2026 (besluit Mitch):** het dot-grid uit het
  Academy-logo, gevectoriseerd naar `favicon.svg` met ico/png-terugval; het eerdere
  tekst-icoon "VD" is vervallen. Gemeten: leesbaar vanaf 32 px, op 16 px een vlek — bekend
  en geaccepteerd. Zodra het nieuwe logo van Van Duren Indoor Padel Centrum er
  is (OPEN.md), vervangt dat dit bestand op dezelfde plekken.
- `<title>` homepage: `Van Duren Indoor Padel Centrum — Padelbaan huren in Son en Breugel`
- `<title>` lessen: `Padel Academy van Duren — Padellessen in Son en Breugel`

Leg dit vast in `docs/schrijfwijze.md`.

---

## 3.1 Bedrijfsgegevens (geverifieerd, gebruik exact deze)

Deze gegevens komen van de live site `indoorpadelcentrum.nl` en zijn leidend voor
footer, contactpagina, schema.org en Google Business Profile.

```
Bedrijfsnaam   Van Duren Indoor Padel Centrum          (handelsnaam, overal op de site)
Rechtsnaam     Van Duren Indoor Padel Centre B.V.     (KvK; Centre, niet Centrum — 6 oktober 2026, B9)
Bezoekadres    Rooijse weg 7, 5691 PA Son en Breugel
Parkeeradres   Vlielandlaan 12, 5691 ZK Son en Breugel
Telefoon       06-19154409          (voorlopig; zie O3b)
E-mail         vanduren@indoorpadelcentrum.nl
KvK            82978344
BTW            NL862678274B01
Openingstijden ma t/m vr  09:00 – 23:00
               za en zo   09:00 – 17:00
Playtomic      https://playtomic.io/van-duren-indoor-padel-centrum/a52205f6-6954-4d82-bda0-b2040fc82dc4
Facebook       https://www.facebook.com/VanDurenindoorpadelcentrum/
Instagram      https://www.instagram.com/vandurenindoorpadelcentrum/
```

De rechtsnaam staat op precies drie plekken: de KvK-regel in de footer, `legalName`
in het schema.org-blok en de twee juridische teksten. Veld `rechtsnaam` in `bedrijf.json`.

Aanvragen uit alle formulieren gaan naar `vanduren@indoorpadelcentrum.nl` —
hetzelfde adres als nu (mailbox sinds 25 september 2026 bij TransIP). Facebook en Instagram horen in de footer én in `sameAs`
van het `SportsActivityLocation`-schema.

**Let op:** het prototype in `03 — Website Bestanden/site/` bevat op elk van deze
punten fouten — adres Wolverstraat 2, KvK 12345678, openingstijden 08:00–23:00 en
weekend tot 22:00. Neem daar niets van over. Het parkeeradres is een apart adres en
hoort zichtbaar op `/over-ons`; bezoekers die op Rooijse weg 7 navigeren staan
verkeerd.

---

## 4. Techniek

**Stack:** Astro 5 + eigen CSS (design tokens als CSS-variabelen). Geen Tailwind,
geen React, geen build-complexiteit die niemand later kan onderhouden.

Waarom Astro terwijl v1 alleen Nederlands is: het levert platte statische HTML op
(dus dezelfde snelheid en SEO als nu), maar layout en content zijn gescheiden. Eén
prijswijziging = één regel in één bestand in plaats van elf HTML-pagina's. En als
EN/ES er later bij komen is dat een contentmap erbij, geen herbouw.

### 4.1 Mapstructuur

```
/
├── CLAUDE.md                  ← dit bestand
├── docs/
│   ├── feedback-eigenaren.md  ← letterlijke wensen Bennet & Martin
│   ├── schrijfwijze.md        ← naam, tone of voice, terminologie
│   └── OPEN.md                ← open punten, bijgewerkt door de agent
├── src/
│   ├── content/nl/            ← ALLE teksten, prijzen, FAQ (md/json)
│   │   ├── bedrijf.json       ← §3.1, één bron voor footer + schema
│   │   ├── tarieven.json      ← §4.2
│   │   ├── lessen.json
│   │   ├── faq.json
│   │   ├── sponsoren.json
│   │   └── evenementen.json   ← gegenereerd, zie §4.3
│   ├── components/            ← Header, Footer, Hero, PrijsKaart, Wizard, …
│   ├── layouts/BasisLayout.astro
│   ├── pages/                 ← routes, bevatten géén losse tekst
│   └── styles/tokens.css      ← design tokens, single source of truth
└── public/
    ├── beeld/                 ← geoptimaliseerde foto's (webp/avif)
    └── video/
```

**Harde regel:** in `src/pages/` en `src/components/` staat **geen** zichtbare
Nederlandse tekst, geen prijs en geen datum. Alles komt uit `src/content/nl/`.
Dit is wat meertaligheid later goedkoop maakt. Wijk hier niet van af.

### 4.2 Tarieven — geverifieerd, in `tarieven.json`

Overgenomen van `indoorpadelcentrum.nl/tarieven/` en `/tarieven-lessen/`, door
Mitch bevestigd op 1 september 2026.

**Baanhuur**

| | Per uur | Per 1,5 uur |
|---|---|---|
| Daluren (vanaf 09:00) | € 22 | € 38 |
| Piekuren (ma–vr 18:30–22:30) | € 42 | € 62 |

*HERZIEN 26 november 2026 (eigenaren via Mitch); was € 28 / € 42 en € 36 / € 54.*
€ 38 voor 90 minuten in de daluren is per uur duurder dan 60 minuten (€ 25,33 vs
€ 22). Nagevraagd en bevestigd als juist — geen tikfout, niet "corrigeren".

Baan 1 en 2 zijn te huren per 1,5 uur; baan 3 en 4 alleen per heel uur, startend
op het hele uur. Dit is praktische informatie die op `/banen` hoort.

**Contractbaan** — HERZIEN 24 september 2026 (Bennet, via Mitch als veldinstructie).
Geen vaste contracttotalen meer maar een **kortingstarief per boeking van 60 minuten**.
De oude bedragen (€ 450 t/m € 1.875 voor 6 en 12 maanden) zijn niet meer geldig en
staan nergens meer in de repo.

| Contract | Daluren 09:00–17:00 | Piekuren 17:00–23:00 |
|---|---|---|
| 5 maanden (zomer) | € 20 per boeking | € 28 per boeking |
| 12 maanden (jaarrond) | prijs op aanvraag | prijs op aanvraag |

*HERZIEN 26 november 2026:* zomer naar € 20 / € 28 (was € 18 / € 25); het
wintercontract (7 maanden) vervalt. Nieuwe contracten worden voortaan 12 maanden;
de eigenaren leveren die prijs nog aan. Tot dan blijft zomer staan (bevestigd).

Het 12-maandentarief is **niet bekend** (O33a): Bennet schreef "de bovenstaande bij
elkaar", en dat is geen bruikbaar tarief. Niet optellen, niet afleiden. Let op: de
piekuren zijn hier 17:00–23:00, bij losse baanhuur 18:30–22:30 (O33b). Beide staan
zoals aangeleverd; niet gelijktrekken tot dat beslist is.

**Lessen** — alle prijzen incl. baanhuur, materiaal en trainer, 60 minuten,
altijd vooraf betalen.

| Lesvorm | Prijs | Groepsgrootte | Reeksen |
|---|---|---|---|
| Proefles | € 100 per les | 1 tot 4 personen | eenmalig |
| Privéles | € 90 per les | 1-op-1 | 5, 8 of 10 lessen |
| Groepsles | € 70 daluren / € 90 piekuren | 2, 3 of 4 personen | 5, 8 of 10 lessen |

**Clinics** — "vanaf € 29,00 p.p." (bron: `indoorpadelcentrum.nl/bedrijfsclinics/`).
Inbegrepen: begeleiding door gediplomeerde trainers en al het materiaal. Horeca
(lunch, borrel, bites) los bij te boeken. Duur en groepsgrootte staan er niet;
zie O19.

**⚠️ Waarschuwing bij het overnemen van content: `/mogelijkheden/` liegt.**
Die pagina (laatst gewijzigd juni 2023, staat vandaag nog live) noemt
"baan huren al vanaf € 20,00 per uur" en "proefles al vanaf € 15,00 pp".
Beide kloppen niet met de tarievenpagina's hierboven — daar staat € 28 en € 100.
Neem **niets** van `/mogelijkheden/` over. De pagina redirect naar `/banen`.
Losse actie voor Mitch: de eigenaren erop wijzen dat er nu twee prijzen naast
elkaar op hun eigen site staan.

### 4.3 Wie past de agenda aan — antwoord op O7

De vraag was of een simpele redactiepagina te bouwen is. Kan wel, maar een
admin-paneel met login, gebruikersbeheer en een database voor **vier tot tien
evenementen per jaar** is niet in verhouding. Gekozen oplossing:

**Bennet houdt de agenda bij in een Google Sheet.** Kolommen: `datum`, `eindtijd`,
`type`, `titel`, `omschrijving`, `inschrijflink`, `zichtbaar`. Bij elke build haalt
Astro dat blad op (gepubliceerd als CSV) en schrijft het naar `evenementen.json`.
Een dagelijkse rebuild op Netlify plus een handmatige "publiceer nu"-knop is genoeg.

Waarom dit en geen CMS: geen inlogsysteem om te onderhouden, geen extra
afhankelijkheid, en Bennet werkt in een programma dat hij al kent. Als er later
tóch behoefte is aan meer redactie (bijv. prijzen of teksten), dan pas een
git-gebaseerde CMS overwegen — niet nu, en niet ongevraagd.

Bouw de agenda-import als één apart scriptje met een duidelijke fallback: is het
blad onbereikbaar of leeg, dan rendert de pagina het lege-staat-blok uit §7.5 en
faalt de build niet.

### 4.4 Hosting

Netlify. Automatische deploy vanaf de `main` branch. Domein
`indoorpadelcentrum.nl` blijft. Oude URL's 301-redirecten naar de nieuwe structuur —
inclusief de nieuwsbriefpagina, die naar de homepage gaat.

---

## 5. Design & kleur

### 5.1 Palet — beslist en doorgerekend

**De tokens staan in `src/styles/tokens.css`. Dat bestand is af en meegeleverd.
Neem het over zoals het is; wijzig geen hexwaarde zonder de contrastverhouding
opnieuw te berekenen.**

Het logo bevat twee kleuren; die zijn leidend. Het lime `#c3f400` uit het prototype
is **verboden** — dat is precies waar de eigenaren over vielen.

**Correctie op een eerdere versie van dit document.** Daar stond: "wit op
`--oranje` haalt AA net niet, gebruik `--inkt` als tekstkleur". Dat klopt niet.
Doorgerekend haalt `--inkt` op `#dd4c13` 4,41:1 — óók onder de 4,5:1. Er bestond
geen tekstkleur die op de logokleur voldeed. Daarom is het palet gesplitst:

| Token | Hex | Rol |
|---|---|---|
| `--oranje-merk` | `#dd4c13` | De exacte logokleur. Logo en decoratieve vlakken. **Draagt nooit tekst.** |
| `--oranje` | `#c04010` | Dezelfde tint, donkerder. De enige oranje die tekst draagt of zelf tekst is. |
| `--oranje-hover` | `#a8340a` | Hover en `:active` op de primaire knop. |
| `--blauw` | `#1d3d90` | Dragende kleur: header, vlakken, koppen. |
| `--blauw-diep` | `#142a64` | Donkerder vlak, focusring op licht. |
| `--inkt` | `#14161c` | Bodytekst. |
| `--grijs-500` | `#5f6672` | Bijschriften. Was `#6b7280`; die zakte op `--grijs-100` naar 4,35:1. |
| `--grijs-100` | `#f2f3f5` | Lichte sectie-achtergrond. |

**Gemeten contrastverhoudingen (WCAG 2.1, sRGB):**

| Combinatie | Ratio | Eis | |
|---|---|---|---|
| wit op `--oranje` (CTA-vlak) | 5,27:1 | 4,5 | ✅ |
| `--inkt` op `--oranje` | 3,43:1 | 4,5 | ❌ **niet gebruiken** |
| wit op `--oranje-hover` | 6,64:1 | 4,5 | ✅ |
| `--oranje` als tekst op wit | 5,27:1 | 4,5 | ✅ |
| `--oranje` als tekst op `--grijs-100` | 4,75:1 | 4,5 | ✅ |
| wit op `--blauw` | 9,89:1 | 4,5 | ✅ |
| wit op `--blauw-diep` | 13,59:1 | 4,5 | ✅ |
| `--blauw` als tekst op wit | 9,89:1 | 4,5 | ✅ |
| `--inkt` op wit | 18,08:1 | 4,5 | ✅ |
| `--grijs-500` op `--grijs-100` | 5,21:1 | 4,5 | ✅ |
| `--oranje-merk` op wit | 4,10:1 | 3,0 | ✅ alleen groot/decoratief |
| `--oranje` naast `--blauw` | 1,88:1 | 3,0 | ❌ zie regel 3 hieronder |

**Drie regels die hieruit volgen en die als CSS in `tokens.css` staan, niet als
goed bedoeld advies in dit document:**

1. Tekst op een oranje vlak is **altijd wit**. Nooit `--inkt`.
2. Het logo-oranje `#dd4c13` draagt nooit letters. Zet je het logo op een
   gekleurd vlak, dan is dat een vlak zonder tekst eroverheen.
3. Een oranje knop op een blauw vlak heeft geen randcontrast (1,88:1) — de
   knopvorm valt weg. Op blauw krijgt de primaire knop daarom een witte ring van
   2px. Die ring haalt 9,89:1 tegen het blauw en 5,27:1 tegen het oranje.

**Verder:**

- Oranje is uitsluitend voor de primaire actie ("Boek een baan"). Eén oranje knop
  per scherm — anders werkt hij niet meer.
- **Het palet klopt met de hal.** In het videomateriaal is te zien dat de banen
  blauw zijn met een oranje/terracotta omloop. Blauw + oranje is niet alleen het
  logo, het is letterlijk wat de bezoeker ziet als hij binnenloopt.

### 5.2 Beeld

De eigenaren willen **veel meer foto's, en het liefst video** — Padel Boxtel is de
referentie. Beeld is hier geen decoratie maar de belangrijkste overtuiging.

**Inventarisatie videomateriaal (gecontroleerd en vrijgegeven, 1 september 2026):**

| Bestand | Formaat | Duur | Inzet |
|---|---|---|---|
| `Van_Duren_Versie_1a.mp4` | **3840×2160 (4K)**, H.264 High, 25 fps, 100 Mbit, 254 MB | 20,3 s | **De hero-master.** Gemeten 2 sep 2026. Door Bennet zelf gemaakt, gebruiksrecht geregeld. Verwerkt naar `hero-1600.mp4` (4,8 MB) en `hero-960.mp4` (2,4 MB) |
| `test/c7181cd4….mov` | **1024×576**, H.264, 25 fps, 1,6 Mbit, 4,1 MB | 20,2 s | Gecomprimeerde export van dezelfde video (gemeten 2 sep 2026). Dertien shots in twintig seconden: overzichten van de hal met spelers, close-up racket en bal. **Te laag voor desktop** — op 1920 breed wordt hij 1,9× opgeblazen en zichtbaar zacht. Wél bruikbaar als voorlopige hero tot de master verwerkt is, en als bron voor het posterframe |
| `Fotos van Bennet/e75c590e….MP4` | 1280×720 met rotatie −90°, dus **staand** | 25 s | Staande clip in een mobiel blok of een lesvorm-kaart. Nooit als desktop-hero |
| `Fotos van Bennet/4776981e….MP4` | 480×864 staand, 1,6 Mbit | 27 s | **Niet gebruiken.** Te lage resolutie, én er staat een herkenbaar kind prominent in beeld — zie O10, dat is een andere vraag dan het gebruiksrecht van de eigenaren |

Bouw de hero-component desondanks zo dat `video` een optioneel veld is en de
poster-afbeelding altijd werkt. De video is nu 254 MB en moet eerst door de
verwerking hieronder; tot dat klaar is draait de pagina op de poster.

**Voorlopig posterframe** staat klaar: `content/beeld/hero-poster-voorlopig-1024.{jpg,webp}`
(frame op 4,5 s: overzicht van de hal met spelers). Vervang hem door een frame uit
de master zodra die verwerkt is.

**Twee dingen in beeld om Bennet te laten kiezen** — geen blokkade:
(1) op de achterwand hangt een spandoek "LA VIDA PADEL", geen Van Duren-uiting;
als dat een evenement was dat voorbij is, is een shot zonder dat spandoek netter.
(2) De close-up toont een racket dat er niet als Babolat uitziet. Voor een centrum
met "powered by Babolat" op het bord is dat een detail dat de partner opvalt.

**Snijden — niet doen.** De montage telt dertien shots in twintig seconden en het
langste aaneengesloten shot duurt 2,6 seconden. Er valt dus geen rustig fragment
uit te knippen: dat wordt een hik, geen loop. De volledige twintig seconden is de
loop. Achter een kop met een donkere gradient eronder werkt dat, mits de kop
stilstaat en er verder niets op de pagina beweegt.

**De hero-video is verwerkt en meegeleverd** (`content/beeld/`):

| Bestand | Formaat | Grootte | Inzet |
|---|---|---|---|
| `hero-1600.mp4` | 1600×900, CRF 31, geen audio | 4,8 MB | desktop, boven 1024px |
| `hero-960.mp4` | 960×540, CRF 30, geen audio | 2,4 MB | tablet, 768–1024px |
| `hero-poster-1920.{webp,jpg}` | 1920×1080 | 152 / 238 KB | poster desktop |
| `hero-poster-1024.webp` | 1024×576 | 62 KB | poster mobiel |

Het posterframe komt uit de master op 13,5 s: spelers op de baan, goede diepte,
het "Padel Academy van Duren"-bord niet in beeld (dat zit op 11,5 s als je het
wél wilt tonen).

**Verwerking (gedaan, hier voor de reproduceerbaarheid):**

- geen audio, `-an`;
- achtergrondloop: `muted autoplay loop playsinline`, met `poster`-afbeelding zodat
  er nooit een leeg vlak staat;
- respecteer `prefers-reduced-motion` — dan alleen de poster;
- laad hem niet op mobiel onder 768px; daar de poster.

**Fotomateriaal — gemeten 15 september 2026, de volledige camerarol.**

257 bestanden van 28 oktober 2025, iPhone 15 Pro: 223 foto's en 34 video's.
Alle foto's zijn **1536×2048 staand**, alle video's **720×1280 staand**. Nul
liggend beeld, nul herkenbare minderjarigen, en op elk bestand staan uitsluitend
Martin en Bennet. Zie O28 (originelen staan nog in iCloud) en O29 (wat ontbreekt).

Verwerkt en klaar in `public/beeld/`:

| Bestand | Formaat | Uit | Voor |
|---|---|---|---|
| `kernpunten-duo-{1080,720}.webp` | 1080×1920 | `IMG_6772` | kernpunten, `keuze: primair` |
| `kernpunten-duo-alt-{1080,720}.webp` | 1080×1920 | `IMG_6771` | reserve |
| `kaart-banen-{1536,768}.webp` | 1536×864 | `IMG_6567` | kaart "Baan huren" |
| `kaart-lessen-{1536,768}.webp` | 1536×864 | `IMG_6676` | kaart "Lessen" |
| `kaart-clinics-{1536,768}.webp` | 1536×864 | `IMG_6748` | kaart "Clinics" |
| `strook-01…12-540.webp` | 540×960 | twaalf beelden | beeldstrook homepage |
| `les-techniek-{1,2,3}-720.mp4` + posters | 720×1280, 8 s, stil | `IMG_6691/6690/6692` | lesvormkaarten |

**Extra beeldmateriaal:** in `02 — Design & Branding/test/` staan opgeslagen
Instagram-pagina's. Die bevatten géén video's, maar wel circa twintig JPG's uit de
eigen feed, waarvan meerdere in **2160×3840** (4K, staand). Dat zijn omslagframes
van reels en ze zijn scherp genoeg voor gebruik op de site — bruikbaar voor de
lesvorm-kaarten en mobiele blokken. Let op: het zijn staande beelden, dus geen
desktop-hero.

**Foto's:** HEIC converteren naar WebP/AVIF. Alle foto's in twee maten
(mobiel/desktop), `loading="lazy"` behalve de eerste boven de vouw. Elke foto krijgt
een beschrijvende `alt`-tekst. Geen "sfeerbeeld".

### 5.3 Typografie

**Sora** voor koppen, **Inter** voor lopende tekst. Besluit van 2 september 2026
op basis van een letterproef op 390px: Lexend (het prototype) is zo breed dat de
formuliervraag "Hoeveel volwassen begeleiders komen mee?" over twee regels breekt
en de tarieventabel buiten beeld valt. Sora heeft dezelfde ronde vormen als de O
en de D in het logo, is smaller, en leest niet als een app. Zelf hosten (`.woff2`
in `public/`, gewichten 600 en 700), niet via Google Fonts.

Kopgroottes staan in `tokens.css` (regel 5). Niet vergroten zonder de meting
opnieuw te doen.

### 5.4 Uitlijning — "gemengd"

Gecentreerd: de hero (kop, subregel, knoppen), sectiekoppen, korte intro's van
maximaal drie regels, en de bevestigingspagina na een formulier.

Links: alles met structuur — alinea's, lijsten, tegels, tabellen, formuliervragen
en chips. Een gecentreerde tabel verliest de lijn tussen label en prijs; een
gecentreerde rij chips staat schots en scheef. Dit staat als CSS in `tokens.css`
(regel 4), niet als advies.

---

## 6. Formulieren: het hart van de opdracht

Alles wat nu "mail je aanvraag" is, wordt een korte wizard van 3 tot 4 stappen.
De aanvraag komt bij Bennet en Martin binnen als **één complete mail** met alle
antwoorden, zodat ze kunnen antwoorden met een voorstel in plaats van met een vraag.

**Gedeelde eisen voor alle formulieren:**

- Werkt zonder JavaScript (progressive enhancement); met JS wordt het een wizard.
- Eén vraag of vraaggroep per stap, voortgangsbalk bovenaan.
- Verplichte velden altijd: naam, e-mail, telefoon.
- Honeypot-veld tegen spam. Geen captcha (drempel).
- Bevestigingsscherm mét samenvatting van wat is ingestuurd, plus een
  automatische bevestigingsmail naar de aanvrager.
- Ingestuurde data ook wegschrijven naar de Netlify-formulierinbox, zodat er een
  overzicht is dat niet in een mailbox verdwijnt.

### 6.1 Clinic-aanvraag (`/clinics`)

**Wat een clinic inhoudt** (van `indoorpadelcentrum.nl/bedrijfsclinics/`, bevestigd
door de eigenaren): vanaf **€ 29,00 per persoon**, inclusief begeleiding door
gediplomeerde trainers, materiaal en toegang tot de horeca. Lunch, borrel en hapjes
zijn optioneel bij te boeken. Het programma wordt naar wens samengesteld.

**Kinderfeestjes** blijven als derde kaart bestaan en krijgen geen eigen logica:
net als bij de andere twee vraagt stap 2 gewoon het aantal personen. Bouw dus geen
apart pad — één wizard, drie ingangen.

Twee extra vragen die alleen bij "Kinderfeestje" verschijnen, en die er zijn om
precies één mailtje te voorkomen:

- **Leeftijd van de kinderen** (keuze: t/m 8 · 9–12 · 13–16 · gemengd). Bepaalt de
  trainer, het materiaal en de opzet; hier wordt anders gegarandeerd naar gevraagd.
- **Hoeveel volwassen begeleiders komen mee?** Relevant voor toezicht en horeca.

Zijn die twee overbodig, schrap ze — maar schrap ze bewust, niet per ongeluk.

Minimum- en maximumaantal personen en de duur van een clinic zijn nog steeds
**niet bekend** (O20). Bouw het aantalveld voorlopig als vrij getal met een zachte
grens van 4 tot 48 en een `<!-- TODO -->`: onder de 4 en boven de 48 wel accepteren,
maar met een regel eronder dat we contact opnemen om het passend te maken. Een hard
maximum verzinnen is erger dan geen maximum — dan wijs je aanvragen af die je wilt
hebben.

Startkeuze — drie kaarten: **Bedrijf / Vriendengroep / Kinderfeestje**. De keuze
bepaalt de vervolgvragen.

**Let op — de content voor twee van die drie kaarten bestaat nog niet.** De
huidige site beschrijft alleen bedrijfsclinics (vanaf € 29 p.p., materiaal en
trainer inbegrepen, horeca los bij te boeken). Over vriendengroepen en
kinderfeestjes staat er nergens iets, terwijl de eigenaren die kaarten wel
expliciet vroegen. Verzin daar geen tekst, prijs of leeftijdsgrens bij: zie O19.
Tot die informatie er is bouw je de drie kaarten met alleen de bedrijfskaart
gevuld, en de andere twee als `<!-- TODO -->` die niet renderen.

| Stap | Vraag | Type |
|---|---|---|
| 1 | Wat voor groep? | Bedrijf · Vrienden · Kinderfeestje |
| 2 | Met hoeveel personen? *(bij Kinderfeestje: "Met hoeveel kinderen?")* | Invoerveld + "Weet ik nog niet", zachte grens 4–48 |
| 2a | *Alleen bij Kinderfeestje:* leeftijd van de kinderen | t/m 8 · 9–12 · 13–16 · gemengd |
| 2b | *Alleen bij Kinderfeestje:* aantal volwassen begeleiders | Aantal |
| 3 | Wanneer ongeveer? | Eén vrij tekstveld + "Weet ik nog niet" *(26 november 2026; was datum + dagdeel, te veel keuzes)* |
| 4 | Ervaring in de groep? | Nooit gespeeld · Gemengd · Ervaren |
| 5 | Horeca erbij? | Niets · Borrel · Lunch · Diner |
| 6 | Bij "Bedrijf": factuur op rekening? | Ja/nee + factuurgegevens |
| 7 | Contactgegevens + opmerking (ook: "eigen idee") | Tekst |

**Het blok "Zo werkt het" (stap 1 t/m 4) van de huidige clinicspagina verwijderen** —
dat legt het mailproces uit dat we juist afschaffen.

### 6.2 Contractbaan-aanvraag (`/banen`)

Expliciete wens: eerst doorvragen, dan pas contact. Toon de tarieventabel uit §4.2
naast of boven het formulier, zodat de aanvrager al weet waar hij aan toe is.

| Stap | Vraag |
|---|---|
| 1 | Welke dag(en) van de week heb je in gedachten? |
| 2 | Welk tijdslot? (daluren 09:00–17:00 / piekuren 17:00–23:00 / specifiek tijdstip — de contracttijden uit §4.2, 6 oktober 2026, B6) |
| 3 | 1 uur of 1,5 uur? (1,5 uur = baan 1 of 2) |
| 4 | 5 maanden (zomer) · 12 maanden (jaarrond)? *(26 november 2026: winter vervallen; 24 september was "5, 7 of 12")* |
| 5 | Met hoeveel vaste spelers? |
| 6 | Contactgegevens |

### 6.3 Lessen (`/lessen`) — antwoord op O1

Playtomic ondersteunt lesboekingen, **maar alleen voor openbare lessen met open
inschrijving.** Proeflessen en privélessen kunnen daar niet doorheen. Daarom:

| Lesvorm | Route | CTA |
|---|---|---|
| **Groepsles** | Aanvraagformulier *(26 november 2026; was Playtomic)* | "Groepsles aanvragen" |
| **Proefles** | Aanvraagformulier | "Plan een proefles" |
| **Privéles** | Aanvraagformulier | "Privéles aanvragen" |

Het lesformulier (proefles, privéles, groepsles) is kort: lesvorm, bij groepsles
"Met hoeveel personen zijn jullie al?" (1–4), niveau (nooit gespeeld /
beginner / gevorderd), voorkeursdagdelen, aantal personen, contactgegevens.
**Geen `mailto:` — nergens op deze pagina.**

Bouw de CTA per lesvorm als één veld in `lessen.json`: `playtomicUrl` óf `formulier`.
Verschuift Playtomic later van beleid, dan is omschakelen één regel.

### 6.4 Playtomic in de site — de boekingskalender zelf

Playtomic ondersteunt officieel een **white-label embed**: je zet de echte
boekingskalender op je eigen domein in plaats van bezoekers weg te sturen. Bron:
`helpmanager.playtomic.com`, "How to Embed Your Club's Playtomic Booking Page
Correctly", geraadpleegd 9 september 2026.

- URL **moet** `https://playtomic.io/wl/{tenant_id}` zijn. De gewone clubURL
  (`playtomic.io/van-duren-indoor-padel-centrum/…`) werkt niet in een iframe.
  Voor Van Duren: `https://playtomic.io/wl/a52205f6-6954-4d82-bda0-b2040fc82dc4`.
- **Harde voorwaarde:** in Playtomic Manager moet de website-URL van de club exact
  gelijk zijn aan het domein waarop het iframe draait — inclusief `https` en
  `www`. Wijkt dat af, dan laadt het iframe niet. Zie O26.
- Bouwregels staan in `banen.json` onder `playtomic`: het iframe wordt **pas na
  een klik** geladen (6 oktober 2026 — de privacyverklaring zegt dat Playtomic pas
  na een klik cookies kan plaatsen; het laden bij scrollen en het noscript-iframe
  zijn daarom vervallen), vaste min-height, en altijd een zichtbare fallbacklink
  eronder voor wie iframes blokkeert of geen JavaScript heeft. Die link gaat naar de
  gewone clubpagina (`bedrijf.playtomic`), **nooit** naar de `/wl/`-URL — die werkt
  alleen in een iframe.
- **26 november 2026:** de kalendersectie rendert pas als
  `banen.playtomic.websiteUrlGeregeld` true is. Tot O26 geregeld is laadde de knop een
  leeg vlak (melding eigenaren: "de boekingskalender werkt niet").

**De Playtomic-API is geen alternatief.** Read-only, levert boekingen en geen
beschikbaarheid, vereist een Champion- of Master-abonnement, moet via de
accountmanager worden aangevraagd en is beperkt tot ongeveer één aanroep per
minuut. Bouw er geen "vrije banen vanavond"-blok op — dat kan die API niet.

### 6.5 "Zo werkt het" — vijf stappen

Padel Boxtel heeft een genummerd blok dat het boekingsproces uitlegt, en dat is
het beste onderdeel van hun site: het beantwoordt precies de vragen die anders
telefonisch gesteld worden. Inhoud staat in `banen.json` onder `zoWerktHet`,
staat op `/banen` én op de homepage.

**Verwar dit niet met het blok dat §12 verbiedt.** Daar gaat het om een "Zo werkt
het" die een *mailproces* uitlegt ("stuur ons een mail, wij sturen een voorstel").
Dat blok gaat er inderdaad uit op `/clinics`. Dít blok legt het zelfbedieningsproces
uit en doet het tegenovergestelde: het haalt contactmomenten weg. Niet schrappen.

De nummers zijn hier betekenisvol — het is een echte volgorde in de tijd.

### 6.6 WhatsApp

Zwevende WhatsApp-knop rechtsonder op elke pagina, `wa.me`-link met een
vooringevulde tekst per pagina ("Hoi! Ik heb een vraag over een clinic…").
Op mobiel altijd zichtbaar, op desktop iets kleiner.
Nummer voorlopig **0619154409** (`https://wa.me/31619154409`) — zet het als één
variabele in `bedrijf.json`, want dit nummer wordt mogelijk vervangen (O3).

---

## 7. Sitemap en wat er per pagina moet gebeuren

Volgorde in de navigatie is een expliciete wens: **Over ons & contact staan
helemaal achteraan.**

```
/                    Home
/banen               Baanhuur
/lessen              Lessen        (= "Padel Academy van Duren")
/jeugd               Jeugd         (navigatielabel "Jeugd"; O25, 15 september 2026)
/clinics             Clinics & bedrijven
/evenementen         Evenementen
/spelregels          FAQ + padelregels (samengevoegd!)
/sponsoren           Sponsoren     (onder "Over ons" in het uitklapmenu, 24 september 2026; O31 vervallen)
/over-ons            Over ons & contact (samengevoegd, laatste item)
```

Vervalt: `/nieuwsbrief` (301 → `/`), losse `/team` (gaat op in `/over-ons`),
losse `/faq` en `/regels` (worden `/spelregels`).

**Navigatie — vier uitklapmenu's (akkoord Bennet, 24 september 2026):**

| Kop | Daaronder |
|---|---|
| Banen | Losse boeking · VIP-daluren · Contractbaan |
| Lessen | Lessen voor volwassenen · Jeugd |
| Groepen | Clinics & bedrijven · Kinderfeestjes · Evenementen |
| Over ons | Spelregels & FAQ · Sponsoren · Contact |

"Over ons" blijft het laatste item. Labels en paden staan in `navigatie.json`.
Toetsenbord: Enter/Space opent, Escape sluit en zet de focus terug op de kop,
pijltjes lopen door de items; `aria-expanded` en `aria-controls` op de kop. Zonder
JavaScript is elke kop een gewone link naar de eerste onderliggende pagina en staan
de items uitgeklapt. Geen hover, alleen klik/tap. O31 is hiermee vervallen; de
tekstlink `Sponsoren` in de footer blijft staan.

### 7.1 Home — gespiegeld op padelboxtel.nl

**Besluit van Bennet, 10 september 2026:** de homepage volgt de sectievolgorde en
blokindeling van padelboxtel.nl. Dit vervangt de eerdere instructie "moet wel wat
anders zijn" — die kwam van de eigenaren en de eigenaren komen er zelf op terug.

Wat wél van Van Duren is: alle kleuren, alle foto's, de video, alle teksten en
alle cijfers. Wat is overgenomen: welke secties er zijn, in welke volgorde, en hoe
elk blok is opgebouwd. Zie §12 voor waar de grens ligt.

**Sectievolgorde (staat als `_sectievolgorde` in `home.json`):**

| # | Boxtel | Van Duren | Verschil |
|---|---|---|---|
| 1 | Volle-breedte carrousel, 4 foto's, geen tekst | **Hero met de 4K-video**, alleen de `h1` en één regel — **geen knoppen** | Video in plaats van carrousel. De `h1` blijft boven de vouw; de knoppen staan in sectie 2, net als bij Boxtel |
| 2 | "Welkom bij Padel Boxtel" + 3 knoppen | **Welkomstband**, gecentreerd, twee knoppen — de enige plek waar ze staan | Boxtel heeft "Club games agenda" als derde; wij hebben dat product niet |
| 3 | Stelling + opsomming + staande foto rechts | **Kernpunten** met dezelfde opbouw, plus ondertekening | Foto rechts op volle sectiehoogte — gebruik een staand 4K-frame (2160×3840) |
| 4 | Vijf genummerde stappen + foto + knop | **"Zo werkt het"** uit `banen.json` | Identieke opzet. Rackethuur-stap ontbreekt nog, zie O27 |
| 5 | Fotokaarten met eigen knoptekst per kaart | **Meer mogelijkheden**, drie kaarten | Boxtel heeft er vier; onze vierde zou naar de lege `/evenementen` gaan |
| 6 | Informatieblok met adres, parkeren, tijden, kaart | **Informatie**, alles uit `bedrijf.json` | Parkeeradres visueel apart met waarschuwing: ander adres dan de hal |
| 7 | Instagram-embed | **Bewegende beeldstrook** met eigen 4K-frames + link naar het profiel | Geen embed: die laadt Meta-scripts en zet cookies, in strijd met §8 |

Daarna de sponsorbalk uit §7.9 en de footer.

**Wijziging 16 september 2026 (Mitch, veldinstructie volgens §11.1, tweede ronde):** de volgorde is
`hero → feitenbalk → mogelijkheden → kernpunten → zoWerktHet → informatie → socialStrook`.
Nieuw blok **feitenbalk** direct onder de hero: een stilstaande blauwe band met zes kale
feiten gescheiden door een ruit (de prijs uit `tarieven.json`), niet klikbaar, geen animatie,
nooit oranje. Altijd één regel: past het niet, dan scrolt de lijst horizontaal — nooit
wrappen, nooit vanzelf bewegen. Geen lopende balk: bewegend plus klikbaar geeft verkeerde
taps, bewegende content langer dan 5 s eist een pauzeknop, en de socialStrook is al een
marquee. De kop van sectie 5 is `Mogelijkheden` (zonder "Meer").

**Twee plekken waar bewust van Boxtel is afgeweken, en waarom:**

1. **HERZIEN OP 15 SEPTEMBER 2026 — de welkomstband is vervallen, de hero draagt alles.**
   Op mobiel bleek de band letterlijk dezelfde zin te herhalen die 300 pixels hoger
   in de hero stond: "Vier indoor banen, zeven dagen per week open". Twee keer
   binnen één schermhoogte.

   Dat is een correctie op de correctie van 10 september. Toen is de dubbele KNOP
   opgelost door hem naar sectie 2 te verplaatsen, maar de dubbele ZIN bleef staan.
   Halve diagnose. De echte oorzaak is structureel: Boxtel heeft die band nodig
   omdat hun hero een kale carrousel zonder tekst is — daar stelt de pagina zich
   pas in sectie 2 voor. Onze hero doet dat al, dus die band had niets nieuws te
   zeggen en vulde zich met een herhaling.

   **De homepage heeft nu zes secties, niet zeven.** De hero draagt de `h1`, één
   regel en beide knoppen. Niet opnieuw toevoegen. "Boek een baan" staat één keer
   in de pagina plus permanent in de sticky header; dat is chrome, geen dubbeling.

   Tekst en knoppen op een foto hebben een **gemeten** scrim nodig, geen geschatte:
   minimaal `rgba(20,22,28,0.70)`. Bij 0,60 haalt wit 4,74:1 op het helderst
   denkbare fotogebied, bij 0,55 nog maar 4,00:1 — onder AA. De oranje knop haalt
   op géén enkel scrimniveau 3:1 randcontrast (1,1 tot 1,3:1) en krijgt dus dezelfde
   witte ring van 2px als op blauw. Alle regels staan in `home.json` onder `hero`.

2. **De oorspronkelijke redenering, hier bewaard zodat hij niet terugkeert.** Boxtel laat de carrousel volledig
   kaal en zet kop én knoppen in sectie 2. Wij zetten alleen de `h1` over de video —
   "Padelbaan huren in Son en Breugel" is de zoekterm waarop gevonden moet worden en
   die hoort boven de vouw. De knoppen blijven in sectie 2, precies zoals bij Boxtel.
   Ze in allebei zetten leverde "Boek een baan" twee keer binnen anderhalf scherm op;
   dat is gecorrigeerd op 10 september 2026. De permanente knop in de sticky header
   vangt de bezoeker die meteen wil boeken.
2. **Geen Instagram-embed.** Zelfde plek, zelfde functie, maar met eigen beeld.
   Een Meta-embed zet trackingcookies en dan is er een cookiebanner nodig — dat
   kost meer conversie dan de feed oplevert.

### 7.2 Banen

- **Bovenaan direct de drie opties**: Losse boeking · VIP-daluren lidmaatschap ·
  Contractbaan. Dit is het eerste wat de bezoeker ziet, niet een introtekst.
- Losse boeking → Playtomic. VIP-daluren → uitlegblok (inhoud hieronder).
  Contractbaan → wizard §6.2.

**VIP-daluren lidmaatschap** (overgenomen van `indoorpadelcentrum.nl/vip-daluren/`,
1 september 2026). Zet dit in `tarieven.json`, niet in de pagina:

- **€ 249,99 per jaar.**
- Drie keer per week spelen tussen 09:00 en 17:00 — meer dan 150 keer per jaar.
- Maximaal één week vooruit reserveren.
- Medespelers die geen VIP zijn betalen een evenredig deel van de baanhuur.
- Aanmelden gaat via Playtomic → het centrum kiezen → *Memberships* →
  *daluren VIP*. Link daar rechtstreeks naartoe; dit is geen formulier.
- Tarieventabel uit §4.2, inclusief de regel dat baan 1–2 per 1,5 uur gaan en
  baan 3–4 per heel uur.
- **Verwijderen:** het uitlegblok over WPT-banen ("Internationale WPT-kwaliteit,
  indoor…") en de statistiekenbalk (`4 Indoor banen · WPT · 7 dagen · 90 min`).
  Letterlijke wens: "mag weg, niet belangrijk."
- **Toevoegen:** blok over de samenwerking met Babolat.
- Sfeerbeelden onderaan.

### 7.3 Lessen

Kop mag luiden: **Padel Academy van Duren**.

- **Verwijderen:** de verwijzing naar "Babolat Padel Academy Madrid" bovenin.
- **Verwijderen:** de zin dat lessen altijd door Martin en Bennet worden gegeven.
  Vervangen door letterlijk: **"Onze gediplomeerde trainers."** Er werken meerdere
  trainers. **HERZIEN 26 november 2026 (eigenaren via Mitch):** er komt een blok
  "Onze trainers" met naam en foto per trainer, op `/lessen#trainers`, met een
  menu-item "Trainers" onder Lessen. Gevuld uit `lessen.json` → `trainers.lijst`;
  zolang die leeg is rendert alleen de zin en staat het menu-item er niet. Nooit
  vullen met een stand-in ("Naam coach"). Toestemming van elke trainer nodig (F61).
- Drie opties: Proefles · Privéles · Groepsles, met de prijzen uit §4.2 en de
  routing uit §6.3.
- **Onder** de drie opties één balk met praktische info: wat neem je zelf mee,
  materiaal inbegrepen, altijd vooraf betalen. Nu zit die info verspreid mét
  mailadres.
- Trainers **niet** prominent; verwerken in een rustig blok onderaan of doorlinken
  naar `/over-ons`.
- **Lesvideo's bestaan wél — maar niet als bestand.** Op de Instagram van Van Duren
  staan technische reels (coach in beeld, met pijl- en cirkelannotaties). Dat is
  precies het materiaal dat de eigenaren bij de lesvormen wilden. Wat ontbreekt zijn
  de originele bestanden: zie O23. Bouw de lesvorm-component met een optioneel
  `video`-veld (portret 9:16) en render géén leeg videovlak zolang dat veld leeg is.

### 7.4 Clinics

Zie §6.1. Verder:

- Drie ingangen als kaarten (Bedrijf / Vrienden / Kinderfeestje), niet als tekst.
- "Eigen idee?" blijft, maar als **laatste vraag in het formulier**, niet als
  mailadres. Letterlijke wens: "Eigen idee, mailen!" — betekent: die mogelijkheid
  moet er zijn, maar hij gaat door dezelfde trechter.

### 7.5 Evenementen

- Agenda-overzicht, gevoed vanuit `evenementen.json` (§4.3).
- **Start leeg.** Alle items op het prototype zijn verzonnen en gaan er integraal
  uit. Bouw een fatsoenlijke lege staat: "Er staat op dit moment geen evenement
  gepland. Wil je op de hoogte blijven? Volg ons op Facebook of Instagram." —
  géén nieuwsbrief-aanmelding.
- Onderaan blok: "Zelf een toernooi organiseren?" → formulier (hergebruik §6.1).
  Gebouwd 6 oktober 2026 als "Zelf iets organiseren?" met de tekst uit
  `evenementen-pagina.json` en de knop "Vraag het aan" naar `/clinics#aanvraag`.
  De lege staat staat in de server-HTML zolang `evenementen.json` geen items heeft.
- **Bevestigd:** er staan op dit moment geen toernooien of clinics gepland. De
  pagina gaat dus live in de lege staat. Dat is geen tekortkoming maar de
  werkelijkheid — verzin er niets bij.

### 7.6 Spelregels (FAQ + padelregels)

Eén pagina, twee secties met een ankermenu bovenaan. FAQ als accordeon, met
`FAQPage`-schema (zie §8). Padelregels eronder, met beeld.

### 7.7 Sponsoren

- Babolat als hoofdpartner. Op de baanborden in het beeldmateriaal zijn verder
  `Martin Glas`, `SRP Zuid BV` en `Accountants Online` te zien. Dat zijn leads, geen
  bevestigde lijst — laat Bennet ze bevestigen voor je ze opneemt.
- Het logogrid werkt met neutrale plaatsen `Sponsor 1` t/m `Sponsor 8` totdat de
  definitieve lijst er is. Duidelijk grijs vlak met de tekst erin, niet gestileerd
  als een echt logo.
- **De sponsorbalk in de footer (§7.9) rendert niet zolang `sponsoren.json` leeg is.**
  Acht lege vakjes onder elke pagina zetten ziet er onaf uit; een sectie die er
  gewoon niet staat valt niemand op. Bouw de component, laat hem verschijnen zodra
  er logo's zijn.
- "Word sponsor" → formulier, geen mailadres. Gebouwd 6 oktober 2026 uit `sponsoren.json`:
  blok "In samenwerking met Babolat" (één zin), "Sponsor worden?" met formulier `sponsor`
  (verzendknop "Neem contact met mij op"). Geen prijzen of pakketten; het logogrid rendert
  pas als `logos` gevuld is, geen grijze vakken.

### 7.8 Over ons & contact

Samenvoeging van `/team` en `/contact`. Verhaal van het familiebedrijf, de coaches,
en verder alle gegevens uit §3.1: bezoekadres, **apart parkeeradres**,
openingstijden, kaart, contactformulier. Gebouwd 6 oktober 2026 uit `over-ons.json`:
intro met de duo-foto van de homepage, "Zo vind je ons" met een gewone link naar
Google Maps (parkeeradres, geen iframe), "Stel je vraag" met de Playtomic-knop
erboven en het contactformulier `contact`. Geen trainersnamen, geen `mailto:`.

### 7.9 Sponsorbalk in de footer

Expliciete wens: **onderaan de homepage én onderaan elke subpagina subtiel de
sponsoren.** Uitvoering: één rij grijswaarde-logo's boven de footer, die op hover
kleur krijgen, klikbaar naar `/sponsoren`. Maximaal 8 logo's, daarna roteren.
Zie de conditie in §7.7.

---

## 8. SEO, techniek, toegankelijkheid, AVG

**SEO**

- Eén `<h1>` per pagina, met het zoekwoord van die pagina.
- `title` en `meta description` per pagina, uit het contentbestand.
- Schema.org JSON-LD:
  - `SportsActivityLocation` op de homepage — naam, adres en telefoon **exact zoals
    §3.1**, openingstijden, geo, `sameAs` naar Facebook/Instagram/Playtomic;
  - `FAQPage` op `/spelregels`;
  - `Event` per item op `/evenementen`.
- `sitemap.xml` en `robots.txt` automatisch genereren.
- **Redirects: de complete lijst staat in `public/_redirects`** en is meegeleverd.
  Die is opgebouwd uit de echte sitemap van `indoorpadelcentrum.nl` (43 pagina's
  en 4 blogberichten, opgehaald 1 september 2026), niet uit aannames. Elk pad
  daarin bestaat vandaag en levert een 404 op zodra de nieuwe site live gaat als
  het ontbreekt. Loop de lijst na livegang handmatig na.
- **Losse actie buiten de site om:** Google Business Profile, Facebook en Playtomic
  nalopen op naam, adres en openingstijden en gelijktrekken met §3.1.

**Performance**

- Lighthouse mobiel: Performance ≥ 90, Accessibility ≥ 95, SEO = 100.
- LCP < 2,5 s. Herovideo mag de LCP niet zijn — de poster wel.
- Geen externe scripts behalve wat strikt nodig is.

**Toegankelijkheid**

- Volledig met toetsenbord bedienbaar, zichtbare focus-outline.
- Wizard-stappen met `aria-live` zodat schermlezers de stapwissel meekrijgen.
- Contrast AA. Video nooit met geluid, nooit zonder pauzemogelijkheid.

**AVG**

- Formuliergegevens gaan naar een EU-regio. Privacyverklaring en
  verwerkingsgrondslag op `/privacy`, voorwaarden en huisregels op `/voorwaarden`
  (teksten letterlijk in `src/content/nl/privacy.md` en `voorwaarden.md`, Mitch,
  6 oktober 2026). Onder elke verzendknop staat de regel met de link naar
  `/privacy`; `Privacy` en `Voorwaarden` staan als tekstlinks in de footer.
- **Veiligheidsslot:** zolang `[BEVESTIGEN` ergens in `src/content/` voorkomt,
  laat `scripts/controleer-bevestigen.mjs` de build falen (`npm run build`).
  Die markeringen staan op regels die de eigenaren nog moeten goedkeuren; Mitch
  haalt ze weg, de agent nooit.
- Geen Google Maps-iframe (plaatst cookies): op `/over-ons` een gewone link
  "Open in Google Maps" naar het parkeeradres.
- Jeugdformulier: "Komt er iemand mee die je al kent?" is ja/nee zonder naamveld
  (6 oktober 2026, B8): geen voornamen van andere kinderen verzamelen zonder dat hun
  ouders dat weten. Bij "Ja": "Dan nemen we bij het indelen even contact met je op."
- `/bedankt` staat niet in de sitemap en heeft `noindex` (B7).
- Geen analytics-cookies zonder toestemming. Advies: gebruik een cookieloze tool
  (Plausible of Vercel Analytics) — dan is een cookiebanner niet nodig.
- Geen Google Fonts vanaf Google's servers (zie §5.3).

**Makersvermelding (9 december 2026, Mitch):** op de onderste footerregel staat na de
copyrightregel "Website door Mr Hostly", gescheiden door een punt, op smalle schermen op een
eigen regel. Alleen de merknaam is linktekst (`https://www.mrhostly.nl/`, nieuw tabblad,
`rel="noopener"`), geen zoekwoorden. Tekst in `navigatie.json` onder `maker`; bij een andere taal
alleen "Website door" vertalen. Zelfde stijl als de copyrightregel, geen logo of script.

---

## 9. Definition of Done — checklist per fase

Draai deze lijst voor je een fase oplevert en rapporteer per punt.

- [ ] Nergens in de repo komt `#c3f400` of een andere groentint voor.
- [ ] `grep -ri "nieuwsbrief"` geeft nul treffers in `src/` — behalve de zin "we versturen geen
      nieuwsbrief" in `privacy.md` (letterlijke juridische tekst, 6 oktober 2026).
- [ ] `grep -ri "mailto:"` geeft nul treffers, behalve op `/over-ons`.
- [ ] `grep -ri "Padel Academy"` komt alleen voor in `lessen.*`, `jeugd.*`, het navigatielabel
      en de alt-tekst van het logo in `bedrijf.json` (derde uitzondering, §3, tot het nieuwe logo er is).
- [ ] `grep -ri "Van Duren Padel Academy"` geeft nul treffers (fout woordvolgorde).
- [ ] Geen "Madrid" op `/lessen`.
- [ ] `grep -ri "Wolverstraat\|12345678"` geeft nul treffers.
- [ ] Adres, KvK, BTW, telefoon en openingstijden komen exact overeen met §3.1.
- [ ] Geen zichtbare tekst, prijs of datum hardcoded in `src/pages` of `src/components`.
- [ ] Elke `<img>` heeft een betekenisvolle `alt`.
- [ ] Geen placeholder die er echt uitziet. Alles wat ontbreekt staat in `docs/OPEN.md`.
- [ ] Lighthouse mobiel gedraaid, scores gerapporteerd.
- [ ] Getest op 375px, 768px en 1440px breed.
- [ ] Elk formulier één keer end-to-end ingestuurd en de ontvangen mail
      gecontroleerd op volledigheid.
- [ ] Alle oude URL's redirecten; handmatig gecontroleerd.
- [ ] `npm run build` faalt zolang `[BEVESTIGEN` in `src/content/` staat; slaagt zodra Mitch de
      markeringen heeft weggehaald.
- [ ] Geen cookies en geen verzoeken naar andere domeinen bij laden en scrollen van welke pagina
      ook; Playtomic pas na een klik.

---

## 10. Fasering

| Fase | Inhoud | Klaar als |
|---|---|---|
| **0** | Repo opzetten, Astro, tokens, layout, header/footer, contentstructuur, `bedrijf.json` en `tarieven.json` gevuld. Geen pagina-inhoud. | Lege maar deploybare site met correcte kleuren, naam en navigatie. |
| **1** | Homepage compleet, inclusief video en sponsorbalk. | Eigenaren kunnen naar de homepage kijken en reageren. |
| **2** | `/banen` en `/lessen`, inclusief contractbaan-wizard en lesformulier. | De twee omzetpagina's staan. |
| **3** | `/clinics` met de volledige wizard, plus `/evenementen` incl. Sheet-koppeling. | Aanvragen komen compleet binnen, Bennet kan de agenda vullen. |
| **4** | `/spelregels`, `/sponsoren`, `/over-ons`. | Alle pagina's staan. |
| **5** | SEO, schema, redirects, performance, toegankelijkheid, AVG. | DoD-checklist volledig groen. |

Fase 1 is het beslismoment: laat die aan Bennet en Martin zien vóór fase 2 begint.
Als de richting daar niet klopt, is doorbouwen weggegooid werk.

---

## 11. Open punten

**Gesloten, ronde 1:** O1 (Playtomic → §6.3), O2 (prijzen → §4.2), O4 (agenda leeg
+ Sheet), O5 (geen lesvideo's), O7 (Google Sheet → §4.3), O8 (Rooijse weg 7),
O9 (KvK 82978344 / BTW NL862678274B01), O12 (chatbot niet van toepassing),
O13 (naamsplitsing akkoord → §3), O15 (VIP-daluren → §7.2),
**contrastbesluit** (→ §5.1 en `tokens.css`), **redirect-inventaris**
(→ `public/_redirects`).

**Gesloten, ronde 2 — akkoord eigenaren, 1 september 2026:**

| # | Besluit |
|---|---|
| O14 | **De hal in `Van_Duren_Versie_1a.mp4` is die van Van Duren en Bennet heeft de opname zelf gemaakt.** Gebruiksrecht geregeld; dit wordt de hero. Mijn eerdere twijfel over de dakconstructie was onjuist — hier genoteerd zodat die discussie niet opnieuw gevoerd wordt. |
| O16 | Facebook en Instagram → §3.1, footer en `sameAs`. |
| O17 | **Webshop vervalt.** Geen betaalsysteem in de nieuwe site; redirects staan in `_redirects`. |
| O18 | **Geen aparte competitiepagina.** Competitie is hooguit een item in de agenda. `/competitie` → `/evenementen`. |
| O11 | Mitch werkt de bestaande privacyverklaring, algemene voorwaarden en reserveringsvoorwaarden bij. Niet nieuw schrijven. |
| — | **Trainers:** meerdere, uitsluitend "onze gediplomeerde trainers", geen namen, geen profielen — ook niet op `/over-ons`. *Herzien 26 november 2026: namen en foto's op `/lessen#trainers`, zie §7.3.* |
| — | **Agenda:** Bennet houdt de Sheet bij. Nu geen toernooien of clinics gepland → live in de lege staat van §7.5. |
| — | **Aanvragen** komen binnen op `vanduren@indoorpadelcentrum.nl`. |
| — | **Sponsoren:** `Sponsor 1` t/m `Sponsor 8` als neutrale vakken; footerbalk verborgen tot `sponsoren.json` gevuld is (§7.7). |
| — | **Beeldmateriaal** mag gebruikt worden — met één uitzondering, zie O10. |
| — | **Opnamedag** voor lesvideo's staat op de wenslijst voor na livegang. |

**Gesloten, ronde 4 — 15 september 2026, akkoord Bennet:**

| # | Besluit |
|---|---|
| O25 | **Jeugd komt terug als eigen pagina `/jeugd`.** Prijzen, reekslengtes en tijdslots bevestigd: € 315 / 8 wk (privé), € 112,50 / 5 wk (2), € 120 / 8 wk (3), € 112,50 / 10 wk (4). De ongelijke reekslengtes zijn BEWUST, geen typefout — daarom toont elke kaart verplicht óók de prijs per les, anders zijn de bedragen onvergelijkbaar. Leeftijd **6 tot en met 14**. Racket en ballen inbegrepen. Alle trainingsdagen gaan door. Alles staat in `jeugd.json`. Redirect `/padel-jeugd-tot-en-met-14-jaar/` aanpassen van `/lessen` naar `/jeugd`. Navigatie: `/jeugd` direct na `/lessen`; overweeg `/sponsoren` naar de footer te verplaatsen zodat het menu niet naar negen items groeit. |
| O30 | **Kinderfeestje-kaart gaat live zónder prijs**, klikbaar, direct naar het aanvraagformulier. Niet als "binnenkort beschikbaar": een niet-klikbare kaart levert de vraag "wanneer dan?" op en die kan alleen in de mailbox landen — precies wat §1 afschaft. Prijs, min/max en duur blijven open (O20) maar blokkeren de kaart niet meer. |
| O31 | **`/sponsoren` gaat uit de hoofdnavigatie.** Acht items in plaats van negen; het lettergrootte-lapmiddel van 0,85rem in de desktopnavigatie kan weg. MAAR: de sponsorbalk in de footer rendert niet zolang `sponsoren.json` leeg is (§7.7), dus zonder maatregel wordt `/sponsoren` een wees zonder één inkomende link. Zet daarom een gewone tekstlink `Sponsoren` in de footer-linklijst — niet de logobalk, die is voorwaardelijk — en laat die altijd staan. |
| — | **`Padel Academy` mag ook in `jeugd.*`** — §3 verruimd, met de voorwaarde dat de naam daar alleen in lopende tekst staat. |
| — | **`naamLesprogramma` uit `bedrijf.json` verwijderen.** Ongebruikt veld dat de grep-regel uit §9 rood houdt zonder iets te doen. |
| — | **Prijzen jeugd zijn bevestigd "voor nu".** Ze staan daarom uitsluitend in `jeugd.json`; een wijziging is één regel in één bestand. |

**Gesloten, ronde 3 — 15 september 2026, na het doormeten van de volledige camerarol (257 bestanden, 28 oktober 2025, iPhone 15 Pro):**

| # | Besluit |
|---|---|
| O19 | **Gesloten.** De foto van Martin en Bennet samen bestond al: `IMG_6772` (reserve `IMG_6771`). Verwerkt tot `kernpunten-duo-{1080,720}.webp`. Fase 1 is niet langer geblokkeerd. |
| O23 | **Gesloten, met kanttekening.** De bronclips bestaan (34 stuks, 720×1280 staand). Drie zijn verwerkt tot `les-techniek-{1,2,3}-720.mp4`. Maar: op élke clip staat één persoon alleen ballen te slaan. Er is geen beeld van lesgeven. De koppeling clip → lesvorm is dus willekeurig en puur sfeer — zet er nooit een tekst bij die suggereert dat dit een les is. |
| — | **Netband.** Op de duo-foto staat "Padel Academy van Duren — powered by Babolat" prominent in beeld, terwijl de `h1` van de homepage "Van Duren Indoor Padel Centrum" is. De eigenaren accepteren dat bewust op 15 september 2026. De grep-regel uit §3 gaat over tekst in `src/`, niet over wat er fysiek in de hal hangt. Niet opnieuw ter discussie stellen. |
| — | **Nul liggend beeld.** 223 van de 223 foto's zijn staand (1536×2048). Elk liggend kader op deze site is een 16:9-uitsnede van maximaal 1536 px breed. Gebruik foto's op kaartformaat, nooit volle breedte op desktop. De hero-video is het enige beeld dat de volle breedte aankan. |
| O10 | **Schoon.** Geen herkenbare minderjarige op één van de 257 bestanden. De regel blijft staan voor nieuw materiaal. |

**Nog open:**

| # | Punt | Blokkeert | Wie |
|---|---|---|---|
| O10 | **Portretrecht van de minderjarige.** De eigenaren geven toestemming voor het beeldmateriaal, maar een clubeigenaar kán die toestemming niet geven voor het portret van andermans kind — dat kan alleen de ouder. Zolang die er niet is: `4776981e….MP4` niet publiceren. Die clip was toch al onbruikbaar (480×864 staand), dus dit kost niets. Dezelfde regel geldt voor foto's met herkenbare kinderen. | Fase 1 | Bennet & Martin |
| O20 | **Clinics: nog twee onbekenden.** Kinderfeestjes zijn geregeld (§6.1: derde kaart, gewoon aantal personen). Nog open: (a) minimum en maximum aantal personen, (b) hoe lang een clinic duurt. Tot die er zijn draait het aantalveld op een zachte grens van 4–48. **En:** geldt de vanafprijs van € 29,00 p.p. ook voor een kinderfeestje, of is dat een ander tarief? Er staat nu één prijs op de site en die is geschreven voor bedrijven. | Fase 3 | Bennet & Martin |
| O21 | **Twee pagina's spreken elkaar tegen over prijzen.** `/mogelijkheden/` (2023) adverteert "baan vanaf € 20,00 per uur" en "proefles vanaf € 15,00 p.p."; `/tarieven/` en `/tarieven-lessen/` (2024/2026) zeggen € 28 daluren en € 100 per proefles. Ik ga uit van de tarievenpagina's omdat die recenter zijn — maar bevestig dat, want als € 20 nog ergens rondzwerft is dat een discussie aan de balie. | Fase 2 | Bennet & Martin |
| O6b | Definitieve sponsorlijst met logo's in vectorformaat. Op de baanborden zijn `Martin Glas`, `SRP Zuid BV` en `Accountants Online` te zien — bevestigen welke daarvan echte partners zijn. | Fase 4 | Bennet & Martin |
| O3b | **Antwoord onduidelijk.** Gevraagd: blijft het 0619154409 óf komt er een zakelijk nummer? Antwoord was "ja". Er wordt gebouwd met 0619154409; verandert dat, dan is het één regel in `bedrijf.json` plus bijwerken op Google, Playtomic en Facebook. | — | Bennet & Martin |
| O26 | **Toegang tot Playtomic Manager.** Nodig om de website-URL van de club exact op het live domein te zetten (`https://www.indoorpadelcentrum.nl`, protocol en www consistent). Zonder die instelling laadt de embed uit §6.4 niet. Vraag ook meteen welk abonnement er loopt — Champion/Master bepaalt of de API überhaupt beschikbaar is, mocht je hem later willen. | Fase 2 | Mitch → Bennet |
| O27 | **Verhuurt Van Duren losse rackets buiten de lessen om, en wat kost dat?** Padel Boxtel noemt € 3 en dat is precies zo'n vraag die anders aan de balie gesteld wordt. Hoort als stap in "Zo werkt het" (§6.5) en als FAQ-antwoord. Nu onbekend. | Fase 2 | Bennet & Martin |
| O28 | **De originelen staan nog in iCloud.** Alle 223 foto's zijn exact 1536×2048 en alle 34 video's exact 720×1280 — dat zijn Apple's iCloud-proxyformaten, niet camerabestanden. Bennet moet in Instellingen → Foto's "Download originelen" aanzetten, wachten tot alles binnen is, en pas dan opnieuw exporteren; of downloaden via iCloud.com. Blokkeert niets, maar elk liggend kader blijft tot die tijd een uitsnede van maximaal 1536 px breed. | Fase 5 | Mitch → Bennet |
| O29 | **Er bestaat geen beeld van klanten, lessen, clinics, horeca, entree of parkeerplaats.** Op alle 257 bestanden staan uitsluitend Martin en Bennet, altijd in een lege hal. De site verkoopt lessen, clinics en gezelligheid achteraf en heeft daar nul beeld van. Opnamedag is toegezegd. Tot die tijd: render geen beeldslot waar geen foto voor is — nooit opvullen met een hal-overzicht dat iets anders moet voorstellen. | Fase 1–4 | Bennet & Martin |
| O32 | **GESLOTEN 13 oktober 2026.** Alle negen regels vrijgegeven door de eigenaren via Mitch (acht akkoord, lesregel aangeleverd: annuleren tot 7 dagen van tevoren, daarna geen restitutie); nul `[BEVESTIGEN` in `src/content/`, build slaagt. *Historie:* GEBOUWD op 6 oktober 2026, nog niet vrijgegeven. `/privacy` en `/voorwaarden` bestaan, de redirects wijzen erheen, elk formulier linkt naar de privacyverklaring. De teksten bevatten negen `[BEVESTIGEN`-regels (bewaartermijnen, annuleren baan/clinic/les, vier huisregels) en zolang die er staan faalt de build. Bennet en Martin keuren ze goed, Mitch haalt de markeringen weg. *Oorspronkelijke melding:* `/privacy` en `/voorwaarden` bestaan niet — en dat is nu een AVG-probleem, geen losse actie meer. Gemeten op de preview (15 september 2026): `/privacy`, `/voorwaarden` en `/reserveringsvoorwaarden` geven alle drie een 404. De redirects `/privacybeleid`, `/algemene-voorwaarden` en `/reserveringsvoorwaarden` wijzen dus naar niets. Ondertussen staan er vier formulieren live die persoonsgegevens verzamelen, waaronder **de voornaam en leeftijd van een minderjarige** op `/jeugd`. §8 eist een privacyverklaring met verwerkingsgrondslag. Dit **blokkeert livegang**, niet fase 5. Bouw de twee pagina's als routes zodra de tekst er is; tot die tijd staat er onder elk formulier geen link naar een pagina die niet bestaat. O11 is hiermee opgewaardeerd van administratie naar blokkade. | **Livegang** | Mitch |
| O33 | **Contractbanen: vier dingen ontbreken nog** (24 september 2026). (a) Wat kost een 12-maandencontract? "De bovenstaande bij elkaar" is onbruikbaar: letterlijk € 18 + € 22 = € 40 per boeking in de daluren, duurder dan de losse € 28. Waarschijnlijk zomer- en wintermaanden elk tegen hun eigen tarief, maar dat is een gok en die komt niet op een tarievenpagina. (b) Piekuren zijn 17:00–23:00 bij contracten en 18:30–22:30 bij losse baanhuur. Eén van de twee is verouderd, of het zijn bewust twee bandbreedtes. Bevestigen. (c) Baan 1 en 2 zijn per 1,5 uur te huren; de nieuwe tarieven zijn alleen per 60 minuten. Kan een contract op 1,5 uur, en wat kost dat? (d) Hoeveel boekingen zitten er in een contract, en betaal je vooraf of per boeking? De oude tabel noemde 20–26× en 45–52×; de nieuwe regeling noemt geen aantal. **Kanttekeningen, geen bevindingen:** het 7-maandencontract is per boeking duurder dan het 5-maandencontract (€ 22 vs € 18, € 34 vs € 25) — logisch als winter het hoogseizoen is en de zomerkorting een vullingsactie, maar één bevestigingsregel waard; en het winterpiektarief van € 34 scheelt maar € 2 op de losse € 36, als propositie bijna niets. | Fase 2 | Bennet & Martin |
| O22 | **Wie beheert het Google-bedrijfsprofiel?** Het adres is bevestigd, maar er is nog geen toegang om naam, openingstijden en telefoonnummer op Google, Facebook en Playtomic gelijk te trekken met §3.1 — de losse actie uit §8. | Fase 5 | Bennet & Martin |

### 11.1 Bronwaarheid voor contentbestanden

**De repo is leidend voor `src/content/nl/*.json`, niet de bestanden die Mitch
aanlevert.** Op 15 september 2026 overschreef een aangeleverde `clinics.json` het
veld `kaartCta`, waardoor de Bedrijf-kaart zijn knop verloor. Oorzaak: het
aangeleverde bestand was gebouwd op een kopie die achterliep op de repo.

**Dit geldt ook voor beeldbestanden, en daar zijn drie aparte oorzaken geweest.**
Een kopie die achterliep (`kaartCta`), een bestand dat nooit in de repo belandde
(`banen.zoWerktHet`), en een zip van 16,6 MB die door de 10 MB-limiet van de
Drive-koppeling niet binnenkwam. Daaruit volgen twee harde regels:

1. **Niets boven 10 MB via de koppeling.** Lever grote sets als losse bestanden of
   als een zip onder 10 MB. Zit iets er niet in, dan is dat een leveringsfout van
   Mitch, geen bouwfout.
2. **Na elke levering verifiëren dat de paden een 200 geven, niet aannemen dat de
   zip is uitgepakt.** Noem in het opleverbericht drie concrete paden en hun status.

Vanaf nu geldt: krijg je een contentbestand aangeleverd, **diff het eerst tegen de
versie in de repo** en meld elk veld dat zou verdwijnen, in plaats van blind te
overschrijven. Ontbreekt een veld in het nieuwe bestand zonder dat de begeleidende
instructie het noemt, dan is dat vrijwel zeker drift en geen besluit.

---

## 12. Wat je juist níét doet

- Geen "Zo werkt het"-uitleg van een mailproces. Dat proces schaffen we af.
- Geen nieuwsbrief, in geen enkele vorm.
- Geen groene of lime accenten.
- Geen tweede primaire knop naast "Boek een baan" in hetzelfde scherm.
- Geen `mailto:`-links als hoofdactie.
- Geen verzonnen data, namen, prijzen of logo's.
- Geen `Van Duren Padel Academy` — de volgorde is `Padel Academy van Duren`.
- Geen Tailwind, geen React, geen headless CMS.
- **padelboxtel.nl mag als voorbeeld dienen — met één grens.** Bennet heeft op
  10 september 2026 gevraagd om de opbouw dichter op Boxtel te leggen, en dat is
  gedaan: §7.1 spiegelt hun sectievolgorde en blokindeling. Sectie-indeling,
  volgorde en layoutpatronen overnemen is normale praktijk en mag.

  Wat niet mag, en wat de opdrachtgever ook niet kan toestaan omdat het niet van
  hem is: **hun foto's, hun teksten en hun grafische bestanden.** Elke zin op deze
  site is zelf geschreven of komt van `indoorpadelcentrum.nl`; elke foto komt uit
  `02 — Design & Branding`. Kopieer geen enkele regel tekst van hun site, ook niet
  "even als placeholder" — dat is precies hoe zoiets blijft staan.

  Praktische grens tijdens het bouwen: heb je een blok nodig en is er nog geen
  Van Duren-content voor, dan render je het niet (`<!-- TODO -->` plus een regel in
  `docs/OPEN.md`). Nooit vullen met hun woorden.
