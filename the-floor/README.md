# The Floor

Multiplayer quiz in de stijl van The Floor. Elke speler kiest een eigen thema, de vloer heeft evenveel vakken als spelers. Wie geloot wordt daagt een buur uit in diens thema; winnaar neemt alle vakken over, tot één speler de hele vloer bezit.

## Kenmerken
- 2 tot 20 spelers, aanvullen met virtuele spelers tot maximaal 6 (altijd minstens 2 echte spelers)
- Loting bevoordeelt spelers met 1 vak, alleen buren uitdagen
- Duelklokken (standaard 45 seconden), fout en pas kosten elk 3 seconden
- Foto's als standaard vraagsoort, opbouwend van eenvoudig naar moeilijk
- Telefoons via QR-code en spelcode, beheerder ziet het antwoord en beoordeelt
- Vragen genereren via kopieerbare AI-prompt (JSON, neutrale naam floor.json), voorbeeldquiz ingebouwd

## Starten
Open `index.html` op tv of laptop, geef namen en thema's in, laad vragen of gebruik de voorbeeldquiz, maak een spelkamer en laat spelers de QR-code scannen.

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
- Themafoto's worden streng gecontroleerd op relevantie: alleen een foto waarvan de titel/bestandsnaam bij het antwoord past (exacte artikeltitel eerst, daarna Commons/Wikidata/zoeken) verschijnt; straten, borden, logo's, kaarten en naamgenoten worden geweigerd; doorverwijspagina's (bv. "Bol" met atlete Femke Bol) tellen nooit als foto, een titel moet door het antwoord gedomineerd worden ("Femke Bol ..." bij "bol" en een boom met iets achthoekigs bij "achthoek" vallen af), een mens als Wikidata-onderwerp wordt geweigerd als het antwoord geen persoon is, en bij een vormen-/meetkundethema zoekt de app eerst op het ondubbelzinnige meetkunde-artikel ("Bol (lichaam)", "Octagon"). Liever geen foto (vraag vervangen) dan een verkeerde. Bij het laden zie je hoeveel passende foto's en fragmenten beschikbaar zijn; een vraag zonder passende foto of fragment kan de beheerder tijdens het duel vervangen zonder strafseconden. Thema vlaggen: de app herkent vlagvragen en zoekt de vlag zelf op ("Vlag van <land>"/"Flag of <country>", ook bij bestaande JSON met alleen de landnaam); landschappen, wapens en kaarten worden geweigerd.
- Geluidsfragmenten starten pas na het voorlezen en tellen pas als hoorbaar na het playing-event; een virtuele speler antwoordt pas na een minimale luistertijd (sterk 3,5 s, gemiddeld 4,5 s, zwak 6 s). Kan een fragment niet spelen (iTunes, netwerk of tv-blokkade), dan verschijnt een concrete melding met opnieuw-speel- en vervangknop, staat de duelklok stil en blokkeert het spel niet.
