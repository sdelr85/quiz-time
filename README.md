# Quiz Time

Overzichtspagina met alle quizspellen. Open `index.html` of surf naar de GitHub Pages-pagina en kies een spel.

## Spellen
Bij elk spel staat het aantal spelers. Virtuele spelers kunnen overal aanvullen tot
6 spelers in totaal. Spellen die (bijna) geen jury nodig hebben (Per Seconde Wijzer,
Cijfers en Letters en Pointless) kan je ook alleen spelen: 1 echte speler tegen
1 tot 5 virtuele spelers. Bij de andere spellen blijven minstens 2 echte spelers nodig,
omdat een echte speler de antwoorden beoordeelt.

- **Switch** (`switch/`) — 2–20 spelers. Rij, plaatsen, duwduel en finale.
- **The Floor** (`the-floor/`) — 2–20 spelers. Vloer veroveren in je eigen thema.
- **De Zwakste Schakel** (`de-zwakste-schakel/`) — 3–12 spelers. Ketting, bank en geheim stemmen.
- **1 tegen allen** (`1-tegen-allen/`) — 3–20 spelers (leukst vanaf ±5). In je eigen thema tegen de hele groep.
- **De Slimste Mens** (`de-slimste-mens/`) — 2–12 spelers. Seconden als score, afvalrondes automatisch berekend, extra rondes altijd zonder afvaller, puzzel en finale.
- **Per Seconde Wijzer** (`per-seconde-wijzer/`) — 1–12 spelers, ook alleen tegen virtuele spelers. Seconden als score, iedereen in eigen tempo.
- **Blokken** (`blokken/`) — 2–12 spelers. Vragen beantwoorden, tetromino's laten vallen en lijnen scoren.
- **Cijfers en Letters** (`cijfers-en-letters/`) — 1–12 spelers, ook alleen tegen virtuele spelers. Langste woord en doelgetal, iedereen tegelijk.
- **Pointless** (`pointless/`) — 1–12 spelers, ook alleen tegen virtuele spelers. Het juiste antwoord dat bijna niemand geeft; hoogste score valt af.

## Publiceren op GitHub Pages
1. Maak een publieke repository met de naam `quiz-time`.
2. Upload de volledige inhoud van deze map naar de repository (hoofdmap, niet in een submap).
3. Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
4. Het overzicht staat op `https://<gebruikersnaam>.github.io/quiz-time/`, de spellen op `.../quiz-time/switch/` en `.../quiz-time/the-floor/`.

De QR-codes in de spellen wijzen naar deze adressen. Heet de repository anders, pas dan het QR-adres in het spel aan.

## Spelen
Open het spel op tv of laptop als host, maak een spelkamer en laat spelers de QR-code scannen met hun telefoon. Het host-tabblad moet open blijven tijdens het spel.

## Startkeuze
Bij elk spel kies je bovenaan hoe je start:
1. **Instellen via laptop** (standaard): alle instellingen op het hostscherm.
2. **Instellen via telefoon**: op de tv/laptop maak je alleen de speelkamer;
   de eerste telefoon die via QR-code of spelcode toetreedt, vult zijn naam in
   en wordt automatisch eerste speler en beheerder, met alle instellingen op
   die telefoon.
3. **Ik speel mee**: wacht tot de speelkamer is aangemaakt en treed toe via
   de QR-code of door de spelcode in te typen.

## Beheerdertelefoon of laptop
Instellingen, prompt kopiëren en het JSON-bestand toevoegen kan op twee manieren,
en beide blijven synchroon: op de laptop/tv-pagina zelf, of op de telefoon van de
beheerder. Open je het spel in de browser op de tv (bv. TV Bro), dan is de
beheerdertelefoon het handigst: verbind als beheerder, pas de instellingen aan op
je telefoon, kopieer daar de prompt (zonder dat je hem ziet), genereer het
JSON-bestand in Gemini/ChatGPT en voeg het daarna op je telefoon toe met
"Vragenbestand toevoegen". Het tv-scherm toont dan het groene
"Vragen ingeladen!"-signaal en je start het spel vanaf je telefoon.

## Geluid op tv
De presentatorstem speelt op de hostpagina (tv of laptop). Browsers blokkeren geluid tot er op die pagina geklikt is. Verschijnt er een knop "Geluid aanzetten" op het tv-scherm, klik daar dan één keer op met de afstandsbediening of muis; daarna hoor je de presentator. Dat is vooral nodig als je alles vanaf de beheerdertelefoon doet en nooit op de tv klikt.
Op de beheerdertelefoon kan je ook "Test stem + piep op tv" tikken en JSON plakken in plaats van een bestand kiezen. De testknop laat de tv/laptop de teststem spelen en meldt op je telefoon of dat lukte; is het geluid op de tv/laptop nog geblokkeerd, dan moet je daar eerst één keer op "Geluid aanzetten" klikken, dat kan niet vanaf de telefoon.
- Beheerder wordt na weggaan naar een AI-app of herladen automatisch herkend (toesteltoken), zodat JSON plakken/uploaden blijft werken. Presentatorstem gebruikt de werkende ResponsiveVoice-route met WebAudio-terugval.

## Foto's en geluidsfragmenten
Foto's worden in elk spel streng gecontroleerd: de foto moet het onderwerp
zelf tonen (een stekelvarken is geen straat). Straten, borden, logo's,
kaarten, vlaggen en naamgenoten worden geweigerd, tenzij het antwoord zelf
zo'n ding is; bij het inladen zie je hoeveel passende foto's en fragmenten
beschikbaar zijn. Een vraag zonder passende foto of fragment kan je tijdens
het spel vervangen. Geluidsfragmenten starten pas na het voorlezen van de
vraag en virtuele spelers luisteren enkele seconden mee voor ze afdrukken,
zodat je het fragment echt hoort; afdrukken stopt het fragment.

JSON-bestand uploaden en JSON plakken op de beheerdertelefoon gebruiken
dezelfde beheerder-autorisatie (persistent toesteltoken). Kom je terug uit
de bestandskiezer terwijl de beheerderrol nog hersteld wordt, dan wacht de
upload even en gaat daarna automatisch verder, in plaats van te melden dat
je beheerder moet zijn.
