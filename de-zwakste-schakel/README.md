# De Zwakste Schakel

Multiplayer quiz in de stijl van De Zwakste Schakel. Spelers in een kring bouwen samen een ketting van juiste antwoorden tegen de klok, roepen op tijd "bank" en stemmen na elke ronde geheim wie eruit moet.

## Kenmerken
- 3 tot 12 spelers, aanvullen met virtuele spelers tot maximaal 6 (altijd minstens 2 echte spelers)
- Ketting 1-2-5-10-20-30-40-50, fout breekt de ketting, bankknop op de telefoon
- Geheim stemmen; alleen de ranking van ontvangen stemmen wordt getoond (tv en telefoons), nooit wie op wie stemde. Bij gelijkspel beslist de sterkste schakel, afvaller krijgt troost
- Finale met 2 spelers, elk 5 vragen
- Telefoons via QR-code en spelcode, beheerder speelt mee en is jury behalve bij eigen beurt
- Vragen genereren via kopieerbare AI-prompt, voorbeeldquiz ingebouwd

## Starten
Open `index.html` op tv of laptop, stel spelers in, laad vragen of gebruik de voorbeeldquiz, maak een spelkamer en laat spelers de QR-code scannen.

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
- Tekstspel: de prompt vraagt geen media. Staat er toch een foto in de JSON, dan wordt ze alleen getoond als de bestandsnaam aantoonbaar bij het antwoord past (geen straat/bord/logo); anders afgekeurd met telling bij het inladen. Een geluidsfragment start automatisch na de vraag en stopt bij het oordeel; een virtuele speler luistert eerst enkele seconden.

- Tv-browser (TV Bro/Mi Cast): veilige marges tegen overscan; het hostscherm schaalt automatisch passend in het viewport (720p/1080p), zonder scrollen of afgesneden randen. Weigert de tv-browser fullscreen, dan verschijnt een eerlijke melding en blijft de automatische schaal werken. Laptop casten blijft de scherpste route.
