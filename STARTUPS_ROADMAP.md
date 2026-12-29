# 🚀 Startup-Pages Roadmap

Jede Startup-Idee der Woche aus dem TMDA Podcast bekommt eine eigene **One-Pager-Seite** — komplett individuell gestaltet, als wäre es ein echtes Produkt. Pro Page eigenes Design, eigene Farben, eigener Aufbau. Kein Shared-CSS.

## Konvention

- **Path**: `/startup/<slug>` → serves `public/startup/<slug>/index.html`
- **Self-contained**: HTML/CSS/JS inline, keine Abhängigkeiten zur Wiki-CSS
- **Eigene SEO**: `<title>`, `<meta description>`, OG-Tags, JSON-LD direkt im File
- **Footer**: dezenter Back-to-Wiki Link mit Folge-Reference
- **Hero-Bild**: Custom SVG (zukünftig optional KI-generierte PNGs unter `public/startup/<slug>/og.png`)
- **Eingehende Links**: Nur auf der `/startup-ideen`-Übersichtsseite via slug-Match in `public/data/startup-pages.json`

## Workflow für neue Startups

1. **Eintrag** in `public/data/startup-pages.json` (folge, ideeMatch, slug, domain, tagline)
2. **Ordner** `public/startup/<slug>/` mit `index.html` anlegen
3. **Page bauen**: komplett individuelles Design, neuer Look gegenüber bestehenden
4. **SEO**: title 50-65 Zeichen, description 140-160, OG-Image
5. **Linken**: `/startup-ideen` Übersicht erkennt slug-Match automatisch → Link erscheint

## Status — 77/77 LIVE ✅ (Folge 66: kein Startup)

**Jede** Startup-Idee aus den Folgen 1-70 hat jetzt eine eigene Page — auch die Spaß-/Low-Score- und ungewerteten Ideen. Jede mit komplett individuellem Design-Stil (kein Stil doppelt). Alle Pages haben oben links einen einheitlichen „← Wiki"-Zurück-Button (injiziert via `scripts/inject-back-button.js`, idempotent).

**Folge 66** („Was macht Xaviers Bentley auf dem Schuldach?!", 2026-09-29, 0:39:10): kein Startup in dieser Folge. Erste Video-Podcast-Folge, thematisch Cancel Culture / Schulgeschichten / Xavier Naidoo. Extrakt und Transkript vorhanden, keine Startup-Page nötig.

### 5/24 (Folge 79)

- [x] **Alles für Erwachsene** · Folge 79 · 5/24 · Pappbilderbuch / Scherenschnitt-Collage (Londrina Solid + Andika, Himmelblau #a9d8f0, Tomatenrot #e23d28, Sonnengelb #ffc629, Wiesengrün #1f8a57, Ultramarin #1f4fbf, Nachtblau #14265c; animierte SVG-Wippe mit kleiner Wippe in der großen, sechs Buchseiten im Fibel-Ton mit Pappkanten, interaktive Steuererklärung zum Ausmalen, 5 von 24 Papiersternen)

### 3/24 (Folge 78)

- [x] **Mentolsperre** · Folge 78 · 3/24 · Technische Blaupause / Blueprint (Barlow Condensed + Space Mono + Architects Daughter, Blueprint-Blau #0b3a8c/#072a68, Linienweiß #e6f0ff, Cyan #7fd6ff, Menthol-Mint #9ff5c9, Warngelb #ffcf4a, Rot #ff6b5a; CSS-Millimeterraster, animiert gezeichnete SVG-Seitenansicht mit Bemaßung und handschriftlichen Callouts, Stückliste Pos. 01–06, interaktive Spieluhr-Programmwahl, Zeichnungs-Schriftfeld mit Bewertung 3/24 und Selbstbewertung 2/24)

### 9/24 (Folge 77)

- [x] **Schloss & Schaft** · Folge 77 · 9/24 · Barock/Rokoko-Ornamentik (Pinyon Script + Cormorant Garamond + Cormorant SC, Weinrot #5a1426/#3a0a17, Gold #b8903a/#e2c47a, Elfenbein #f8f1e2, Pergament #efe3c8, Puderblau #a9c6cc/#5f8a93; SVG-Wappen mit Krone/Burg/Schlüssel und Spruchband „NOBLESSE OBLIGE", Rocaille-Ecken, Kartuschen-Karten, Muschel-Wellenkante, interaktive „Partie"-Vorschau mit Stammbaum-Balken, Siegel „9 von 24")

### 7/24 (Folge 76)

- [x] **Gutlasch-Kanone (Foodblaster)** · Folge 76 · 7/24 · Art Deco / Golden-Twenties-Plakat (Limelight + Poiret One + Josefin Sans, Schwarz #0f0e0c, Nacht #16201f, Petrol #1f4e4a, Gold #c9a23f/#e6c873, Creme #f3ead3, Weinrot #7a1f2b; Sonnenstrahlen-Hero, SVG-Kanone mit Parabel und fliegender Schicht-Kapsel, Kapsel-Querschnitt mit sechs Schichten, Rauten mit römischen Ziffern, Doppelrahmen-Karten, abgeschrägte Tarif-Karten)

### ungewertet (neue Folgen)

- [x] **Badewannen-Control** · Folge 75 · ungewertet (Nisse: „zu gut") · Japanese Sentō/Ofuro × Smart-Home App UI (Zen Kaku Gothic New + DM Mono, Steam #f7f2ec / Hinoki-Braun #4a3728 / Onsen-Teal #2a7a7a / Torii-Rot #c05030, App-Bar-Mockup in Dark-Mode, iOS-Phone-SVG mit Temperatur-Control, zweifarbiges Light/Dark-Split-Layout)

### 3/24 (neue Folgen)

- [x] **Find my Fisch** · Folge 74 · 3/24 · Tiefseekarte × Expeditions-Logbuch × Sonar-Display (Playfair Display + Courier Prime, Deep-Sea-Navy #060e1c / Biolumineszenz-Grün #00e8b0 / Parchment-Map #c8a96e, Sonar-SVG mit GPS-Wal Timmy + Glasstrohhalm, Schiffslog-Ästhetik)

### 8/24 (neue Folgen)

- [x] **Scheinwurst** · Folge 73 · 8/24 · Future-Food Industriedesign / Ernährungswissenschaftliche Studie (IBM Plex Sans + IBM Plex Mono, Off-white #F2F1EE / Deep Space Blue #0B0F2A / Accent Orange #E55B2B / Metal Blue #8A9BB5, SVG Produktquerschnitt-Diagramm mit Magenexpansions-Visualisierung, klinische Spezifikationsraster-Ästhetik, Charge-Nummer TopBar, Dot-Status-Indikator)

### 18/24 (neue Folgen)

- [x] **Zum nassen Stiefel** · Folge 72 · 18/24 · Bremer Sagenbuch / Norddeutsche Schankhaus-Folklore (Uncial Antiqua + IM Fell English + Lora, Parchment #F5E6C3 / Chestnut #5C2E0E / Amber #B8740A / Forest #2A4219, Heraldik-Schild-SVG mit Stiefel-Emblem, Holzmaserung-Overlay, Storybook-Rahmen mit Doppellinie, mittelalterliche Gasthaus-Ästhetik)

### 17/24 (neue Folgen)

- [x] **Wissen macht Klick** · Folge 71 · 17/24 · Retro-Bildungsfernsehen / ARD-Schulfernsehen Pastiche (Montserrat + Quicksand, Navy #0D3B66 / Amber #F4C842 / LCD-Grün #39FF14, Retro-TV-Monitor-SVG mit Lern-Quiz-Screen, Scanlines, Kindercomputer-Ästhetik)

### 22/24 (neue Folgen)

- [x] **CapSoul** · Folge 70 · 22/24 · Premium Consumer Health Brand × Pharmazeutische Kapselässthetik (Syne + Jost, Mint #00b288 / Amber #f49c3a / Ink-Dunkel, animierte Kapsel-SVG mit 360°-Kamera, Split-Pill-Farbkonzept, Rings-Pulse-Animation, Spezifikations-Raster im Dark-Mode)

### 8/24 (neue Folgen)

- [x] **Einlenkrolle.de** · Folge 69 · 8/24 · Kaiserliches Patent-Dokument / Wilhelminische Patentschrift (Cinzel + Lora, Pergament/Tintenschwarz/Siegel-Rot/Gold, technische Schnittzeichnung SVG, Gebrauchsmuster-Rahmen, aged-paper Textur)

### 1/24 (neue Folgen)

- [x] **nippelheilung.org** · Folge 67 · 1/24 · Heritage Dairy / Vintage Milk Brand (Libre Baskerville + Source Sans 3, Navy/Cream/Cardinal-Red/Amber, botanische SVG-Illustration, Milchflasche mit Schmetterlings-Emblem, Vintage-Druckfarben-Ästhetik)

### 5/24 (neue Folgen)

- [x] **Presseller** · Folge 65 · 5/24 · Bauhaus/Werkzeugkatalog × Küchentechnik (Josefin Sans, Bauhaus-Rot/Gelb/Schwarz/Creme, hydraulisches Teller-Mechanismus-SVG, Technische-Zeichnung-Ästhetik)

### 20/24 (neue Folgen)

- [x] **Ich bin kein Fan von...** · Folge 63 · 20/24 · Punk-Fanzine / Xerox Cut-and-Paste (Anton + Space Mono, Schwarz/Weiß/Rot, Rotations-Animation, Siebdruck-T-Shirt-SVG)

### unbewertet (neue Folgen)

- [x] **COOOLER — die Eiskonfekt-Decke** · Folge 64 · unbewertet · Premium Bedding × Molecular Science (Comfortaa + DM Mono, Eisblau/Minze/Schokolade, Hex-Muster-SVG, Dark-Mode)

### 5/24

- [x] **TURMBLICK** · Folge 62 · 5/24 · Berliner BVG-Schild / Wayfinding retro-urban (Exo 2 + Space Mono, BVG-Gelb/Berlin-Navy/Signal-Rot, Fernsehturm-SVG mit angeschrägten Bezirks-Scheibchen, Wegweiser-Pfeilschilder)

### 18/24

- [x] **Glasur-Trommeldrucker (GTD-1)** · Folge 58 · 18/24 · azulejo Keramik-Handwerk × Inkjet-Tech (Crimson Pro + JetBrains Mono, Kobaltblau/Elfenbein/Terrakotta, Fliesenmuster-SVGs)

### 11/24

- [x] **ausrede.io** · Folge 60 · 11/24 · forensic evidence / crime scene coldcase (Special Elite + Courier Prime, Police-Tape-Yellow/Dunkelrot/Schwarz, Polaroid-Beweisfotos, Tatortband-Header)
- [x] **ZEITSYSTEM 100 (Die 100-Minuten-Stunde)** · Folge 57 · 11/24 · Splitflap Departure Board / Dezimalzeit (IBM Plex Mono + Rajdhani, Amber/Charcoal, animierte Dezimaluhr)

### 22/24 — Top-Tier

- [x] **Corty Soul** · Folge 59 · 22/24 · biohacker dashboard / quantified-self data viz (Space Grotesk + Space Mono, #070b12 dark, neon green #00d9a3 + purple #7c5cfc, live Kortisol-SVG-Chart)
- [x] **Operation Nordstrand (Mond-Abschuss)** · Folge 53 · 14/24 · staatliche Weltraum-Behörde / Space-Race-Propaganda (Kosmos-Navy, Gold/Silber, Zertifikat)
- [x] **Der Glasturm** · Folge 54 · durchgefallen (kein expliziter Score) · NEOM „The Line"-Minimalismus (Glas-Weiß, Gletscherblau, ultradünne Grotesk)
- [x] **Chip und Chap** · Folge 55 · 7/24 · Sleep-Tech Nacht-Look (Indigo/Cyan-Glow, Bricolage Grotesque + DM Sans)
- [x] **HATS — Hot Air to Sock Adapter** · Folge 45 · industrial engineering
- [x] **windradhologramm.de** · Folge 44 · eco-tech cynical
- [x] **Das letzte was ich sehe.de** · Folge 41 · dystopian medical
- [x] **Tabletten-Matrjoschka** · Folge 32 · pharma luxury serif
- [x] **Kinderstimme Navi** · Folge 8 · friendly pastel app-store

### 21/24

- [x] **Zusammenfuehren.de** · Folge 28 · brutalist mono

### 20/24

- [x] **THE 500** · Folge 39 · performance-athletic neon
- [x] **LEVEL Wohnmobil-Levelling** · Folge 26 · outdoor premium magazine
- [x] **F·P·G Fingerabdruck-Handschuhe** · Folge 34 · classified dossier
- [x] **LIKE MIKE** · Folge 10 · travel-influencer luxury

### 19/24

- [x] **Shability** · Folge 48 · peer-economy warm-handshake (Nunito + coral/forest-green)
- [x] **LKW-plane-kostenlos.de** · Folge 2 · highway brutalism

### 18/24

- [x] **Hello Flowers** · Folge 38 · minimalist Aesop-apothecary (Cormorant + sage/clay)
- [x] **rapidnews.com** · Folge 35 · tabloid Boomer-press (Anton + red/yellow blink)
- [x] **AURA Body-Tracking-Anzug** · Folge 27 · medical sports-tech (IBM Plex + cyan/white)
- [x] **FITS Silikonfinger** · Folge 16 · surgical minimal (Manrope thin/bold)
- [x] **Reborn.gov** · Folge 14 · government passport (Source Serif + cream/seal-red)

### 17/24

- [x] **neuhier.de** · Folge 46 · audio-podcast warm pastel (Outfit + orange)
- [x] **ROAD FREE — Google Maps Rich** · Folge 22 · gold luxury exclusive (Marcellus + black/gold)
- [x] **MY MOST PRIVATE BAG** · Folge 19 · fashion editorial (Playfair Display + black/cream)

### 16/24

- [x] **Hellflowers — Keine Macht den Stil-Pflanzen** · Folge 50 · desert/cactus eco (Fraunces + sand/cactus/bloom)
- [x] **TUBSUIT** · Folge 21 · beach/surfer pastel (Fredoka + aqua/coral)
- [x] **Unicorn ImmoScan** · Folge 4 · proptech editorial (DM Serif Display)

### 14/24

- [x] **Zero You Go** · Folge 37 · bathroom-hygiene pastel (Outfit + soap-green)
- [x] **Hör auf — Habit Detector** · Folge 3 · health-app dark green (Plus Jakarta + neon)

### 13/24

- [x] **Schwabenpresse** · Folge 18 · schwäbisch traditional (Yeseva One + kraft paper)
- [x] **Tinklies®** · Folge 15 · whimsical bathroom-tile (Pacifico + tile blue/pink)
- [x] **KNARSCH** · Folge 12 · y2k cyberpunk (Major Mono + purple/cyan)

### 12/24

- [x] **Bitter Sleeve™** · Folge 43 · energy-drink lime (Bebas Neue + lime/black)
- [x] **DRIVEMARKT** · Folge 20 · arcade pixel-art (Press Start 2P + neon)

### 11/24

- [x] **Reroute Your Praise — Kaba-Spiegel-Satellit-Abo** · Folge 49 · celestial astro-spiritual SaaS (Amiri + Space Grotesk, midnight/gold/beam)
- [x] **Hundeschule der anderen Art** · Folge 11 · xerox flyer (Special Elite + Patrick Hand)
- [x] **WHAT LIFE WEIGHTS** · Folge 9 · contemplative magazine (Cardo + olive/cream)

### 7/24

- [x] **DKC — Dog-Kot-Catcher** · Folge 61 · 7/24 · German Engineering / Maschinenbau (Rajdhani + Source Sans 3 + Share Tech Mono, Anthrazit/Rot/Hellgrau, technische Schemazeichnung, DIN-Tabellenlayout)

### < 10 — Spaß-/Low-Score- & ungewertete Ideen (neu)

- [x] **Die AOK-Biegung** · Folge 52 · 3/24 · DDR-Planwirtschaft Propaganda Poster / Konstruktivismus (Oswald + Source Serif 4, Rot/Beige/Stahl, Constructivist diagonal stripes)
- [x] **AQUAVION — wassergelagertes Flugzeug** · Folge 51 · 7/24 · aqua flotation / zero-gravity wellness (Sora + Hanken Grotesk, Spa-Türkis/Glas-Doppelwand, schwebende Partikel, Schneekugel-Motiv)
- [x] **Ad Music / Add Music** · Folge 6 · 9/24 · music-streaming neon (Equalizer/Waveform, cyan)
- [x] **Die Kiste von Gabba** · Folge 56 · 8/24 · Gabba-Rave/Berlin-Club dark-techno (Share Tech Mono + Barlow Condensed, Neon-Grün/Schwarz, Scanlines)
- [x] **Kofferreisen.de** · Folge 40 · 8/24 · billig-airline boarding-pass (navy/gelb, Perforation)
- [x] **Was-Verdient.de** · Folge 29 · 6/24 · fintech bloomberg-terminal (mono, grüne Ziffern, Ticker)
- [x] **Zauberinternat Live (Hogwarts Big Brother)** · Folge 17 · 6/24 · streaming OTT cinematic dark-academia (emerald/gold)
- [x] **Schugon** · Folge 13 · 6/24 · retro teleshopping infomercial (rote Starbursts, Vorher/Nachher)
- [x] **Das schwarze Weltkleid** · Folge 47 · 5/24 · avantgarde haute-couture monochrom (rein schwarz, ultradünn)
- [x] **ROLLBED — Fahrbares Hotel** · Folge 24 · 4/24 · industrielle Fracht/Logistik (stahl/container-orange)
- [x] **Hup-Alarm** · Folge 25 · 2/24 · behörden emergency-broadcast (hazard gelb/schwarz, Sirene)
- [x] **Punching Bulb (PUNCHBÄLLØ)** · Folge 5 · 2/24 · flatpack Möbelkatalog (blau/gelb, Montageanleitung)
- [x] **Steuerquartett** · Folge 31 · 0/24 · Amtsformular × Quartett-Karten (amtsgrau, Stempel)
- [x] **Blinkerhand** · Folge 42 · ungewertet · automotive aftermarket tuning (carbon, DIN-Maßzeichnung)
- [x] **Garbage Pro 360 (G60)** · Folge 36 · ungewertet · Apple-keynote-Parodie (grau/weiß, ultradünn)
- [x] **Jonas von Schwan — Schwan-Export** · Folge 33 · ungewertet · luxus-export Handelshaus (creme/teal/gold ornamental)
- [x] **Fanta GNU** · Folge 1 · ungewertet · softdrink retro-wüsten-pop (orange, Sahara, Hitzeflimmern)

## Konvention bei NEUEN Folgen

Jede neue Folge mit Startup-Idee bekommt eine eigene Page (unabhängig von der Punktzahl):
1. Roadmap-Eintrag in dieser Datei ergänzen
2. PR-Template-Checklist hat dafür eine eigene Checkbox (siehe `.github/PULL_REQUEST_TEMPLATE.md`)
3. Page mit komplett neuem Style (siehe Liste oben — keinen Stil doppelt)
4. Eintrag in `public/data/startup-pages.json` + `node scripts/inject-back-button.js` ausführen
