# Switch

Multiplayer quiz in de stijl van het tv-programma Switch. Spelers staan in een rij, plaats is de score, geen punten. Elke ronde anagram + vragen, telkens valt de laatste af, met duels bij 3 spelers, een duwduel bij 2 spelers en een finale van plaats 5 naar 1 tegen de klok.

## Kenmerken
- 2 tot 20 spelers, aanvullen met virtuele spelers tot maximaal 6 (altijd minstens 2 echte spelers)
- Fout antwoord kost vanaf ronde 1 altijd 1 plaats (+3/-1, +2/-1, +1/-1, +2/-1 in de opvulfases); bij de laatste 3 spelers blijft het: 4 spelers +2/-2, 3 spelers duels, 2 spelers duwduel
- Telefoons als drukknoppen via QR-code en spelcode, beheerder speelt mee
- Vragen genereren via kopieerbare AI-prompt (JSON, neutrale naam switch.json), voorbeeldquiz ingebouwd
- Foto- en geluidsvragen, Vlaamse presentatorstem, pauzeren en hervatten

## Starten
Open `index.html` op tv of laptop, stel spelers en leeftijd in, laad vragen of gebruik de voorbeeldquiz, maak een spelkamer en laat spelers de QR-code scannen.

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

- Tv-browser (TV Bro/Mi Cast): veilige marges tegen overscan; het hostscherm schaalt automatisch passend in het viewport (720p/1080p), zonder scrollen of afgesneden randen. Weigert de tv-browser fullscreen, dan verschijnt een eerlijke melding en blijft de automatische schaal werken. Laptop casten blijft de scherpste route.
- Foto's worden streng gecontroleerd op relevantie: alleen een foto waarvan de titel/bestandsnaam bij het antwoord past (exacte artikeltitel eerst, daarna Commons/Wikidata/zoeken) verschijnt; straten, borden, logo's, kaarten en naamgenoten worden geweigerd. Bij het laden zie je hoeveel passende foto's en fragmenten beschikbaar zijn; een vraag zonder passende foto of fragment kan de beheerder tijdens het spel vervangen. Bij een vlagvraag vraagt de prompt zoekterm "Flag of <land>" in plaats van alleen de landnaam.
- De vraagtekst staat pas op de tv als ze helemaal voorgelezen is en niemand drukte; wie tijdens het voorlezen drukt, antwoordt op wat hij hoorde en ziet de vraag niet alsnog. Herverbinden na een pauze: opnieuw scannen en je eigen naam aantikken (ook als die nog "bezet" toont) geeft de naam meteen terug aan hetzelfde toestel.
- Geluidsfragmenten starten pas na het voorlezen en tellen pas als hoorbaar na het playing-event; virtuele spelers drukken pas na een minimale luistertijd (sterk 3,5 s, gemiddeld 4,5 s, zwak 6 s). Kan een fragment niet spelen (iTunes, netwerk of tv-blokkade), dan verschijnt een concrete melding met opnieuw-speel- en vervangknop en blokkeert het spel niet.

- Duwduel reserveert altijd 20 finalevragen voor de finale zelf, zodat een heel lang duwduel de finale niet zonder vragen zet; raakt de rest op, dan kiest de beheerder de finalist.
