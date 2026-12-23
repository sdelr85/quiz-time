# Cijfers en Letters

Multiplayer Cijfers en Letters voor 1 tot 12 spelers (alleen kan ook, tegen virtuele spelers), iedereen tegelijk op de telefoon, telkens valt de laagste af. Online: https://sdelr85.github.io/quiz-time/cijfers-en-letters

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

## Tijd per ronde
In de instellingen (laptop en beheerdertelefoon, synchroon) stel je apart in
hoeveel tijd er is voor letterrondes (woord maken, standaard 30 seconden) en
cijferrondes (wiskunde, standaard 45 seconden): 15 tot 120 seconden, in
stappen van 5. De finale gebruikt dezelfde tijden per beurt.

## Rekenstappen en voorlezen
Bij cijfers bouw je de berekening stap voor stap. Na "Stap toevoegen"
begint de volgende stap leeg; de gouden uitkomst staat in de pool en kies
je zelf opnieuw als je hem wil gebruiken. Berekeningen worden natuurlijk
voorgelezen zonder haakjes uit te spreken, met korte pauzes voor de
groepering, bijvoorbeeld "100 plus 5, maal 3, min 7".

## Letterrij en doorloop
De getoonde letterrij op tv en telefoon vormt zelf nooit een bestaand woord:
zodra de gekozen letters in volgorde een woord zouden vormen, wordt de rij
gehusseld (alle letters blijven beschikbaar om te tikken/slepen). Ook de
"Hussel letters"-knop op de telefoon zet geen woord in de letterbank.
Boodschapfases (ronde-intro, "Letters", "Cijfers") hebben een veiligheids-
deadline: als de presentatorstem-callback verloren gaat (bv. door een
herhaling na "Geluid aanzetten"), gaat het spel toch verder in plaats van
vast te lopen, en de beheerder heeft altijd een "Verder"-knop.

## Onthulling overlopen
Bij cijfers loopt de presentator bij de onthulling eerst de beste
berekening van de spelers over (naam, berekening natuurlijk voorgelezen
zonder haakjes, uitkomst en afstand tot het doelgetal) en daarna de
correcte oplossing. Haalde iemand het doelgetal exact, dan wordt alleen
die berekening overlopen en gezegd dat het exact was, zonder de oplossing
nog eens te herhalen. Kan het doelgetal niet exact (alleen bij een
aangeleverde set), dan zegt hij wat het dichtst mogelijke was.
Bij letters zegt de presentator het langste woord van de spelers en
daarna het langste woord dat met de letters kon, als dat langer is dan
wat de spelers vonden; vonden zij al het langste, dan zegt hij dat erbij
zonder een ander woord te herhalen. Dezelfde regels staan op tv en op de
telefoons. De onthulling blijft staan tot de presentator uitgesproken is.
