# De Slimste Mens

Multiplayer quiz in de stijl van De Slimste Mens, voor maximaal 12 spelers. Iedereen start met basisseconden, seconden zijn de score en telkens valt de speler met de laagste seconden af.

## Verloop
- Altijd eerst 3-6-9: iedereen kan drukken, snelste antwoordt, 10 seconden per juist antwoord en 30 bonus bij vraag 3, 6, 9 en 12, niemand valt af
- Afvalrondes in het midden worden automatisch berekend op basis van het aantal spelers; de overige middenrondes kan je als extra ronde toevoegen, altijd zonder afvaller: De Lijst, Samengestelde woorden (10 aanvaarde woorden, 5 vinden), De uitzondering (5 reeksen van 4 items; tik telkens het item aan dat niet bij de andere drie past, juist is +20 seconden, bij fout vullen de anderen behalve de jury om beurten aan met elk één poging per reeks; de app controleert zelf en toont de uitleg pas bij de onthulling), Geluidsfragment (titel, artiest, jaartal met 2 gokken, nationaliteit), Waar ben ik (4 foto's, stad zeggen), Wat zit erin (4 hoofdingrediënten), Krantenkop (Vlaams, cruciaal woord ontbreekt)
- Vanaf ronde 2 krijgt elke speler een eigen vraag met deelantwoorden, alleen seconden winnen terwijl de klok afloopt, aanvullen door alle andere deelnemers behalve de jury, te beginnen met de laagste score. De score mag onder nul gaan: buiten de finale stopt de klok niet bij nul en speel je verder met een negatieve score
- Einde altijd: Puzzel met 5 spelers (12 woorden, 3 verbanden van 4, origineel maar herleidbaar; hoogstens 1 verband echt cryptisch, geen te ver gezochte links), De omschrijving met 4 (10 bijzondere omschrijvingen uit één categorie, elk hoogstens één keer getoond en nooit herhaald; aanvullen gebeurt uit geheugen zonder de omschrijvingen opnieuw te zien, alleen antwoordvakjes en gevonden antwoorden; passen voor de hele beurt doet alleen jury/beheerder), Collectief Geheugen met 3 (foto met korte beschrijving zonder trefwoorden erin, 5 trefwoorden; staat er toch een trefwoord in de beschrijving, dan waarschuwt de app en kan de vraag vervangen worden), Finale met 2 (laagste score begint elke vraag; past die, dan vult de andere finalist aan; op nul staan in de finale is dood en de andere wint; wie vlak voor de finale op of onder nul staat, kan de finale niet beginnen, valt af en de andere finalist wint zonder finale)
- Het aantal afvalrondes in het midden is spelers min 5

## Kenmerken
- De AI-prompt bevat een variatieblok met een willekeurige seed: elke generatie kiest een andere invalshoek/themaset, vermijdt standaardvragen en de voorbeelden uit de prompt zelf, en varieert bij Collectief Geheugen en liedjes decennia, genres en landen
- Aanvullen met virtuele spelers tot maximaal 6 (altijd minstens 2 echte spelers)
- Telefoons via QR-code en spelcode, beheerder speelt mee en is jury, met vervanger tijdens zijn eigen vraag of aanvullen
- Vragen genereren via kopieerbare AI-prompt, voorbeeldquiz ingebouwd; bij het inladen worden foto's en geluidsfragmenten echt gecontroleerd
- Foto's tonen degelijk het onderwerp: de zoekterm in de prompt is alleen het onderwerp zelf, en een foto telt alleen als dat onderwerp echt in de bestandstitel staat (stekelvarken is geen straat, stemvork is geen vork). Bij Waar ben ik moet de titel de stad zelf herkenbaar maken (stad + landmark/stadsbeeld, of een uniek landmark zoals de Eiffeltoren); een generieke straat of een landmark van een andere stad wordt geweigerd. Anders wordt de vraag vervangen
- Geluidsfragment speelt op een vast, mee ontgrendeld element op de tv; speelt het niet, dan staat dat concreet op tv en beheerdertelefoon met een vervangknop, en het spel loopt gewoon door. Een virtuele speler luistert eerst enkele seconden naar het fragment voor hij antwoordt of past

## Starten
Open `index.html` op tv of laptop, stel spelers en rondes in, laad vragen of gebruik de voorbeeldquiz, maak een spelkamer en laat spelers de QR-code scannen.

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
