## Wat is de color analyser test
Door de [Colour Contrast Analyser (CCA)](https://www.tpgi.com/color-contrast-checker/) te gebruiken kan je gemakkelijk zien of een kleur een goed contrast heeft. Dat is van belang voor mensen die (kleuren)blind of slechtziend zijn. Daarnaast is een goed contrast belangrijk om belangrijke objecten aan te duiden. In de CCA zie je natuurlijk de kleuren die zijn geselecteerd voor de test, maar daarnaast zie je ook de WCAG resultaten. Hierin word gekeken of het contrast voldoet aan de termen om goed toegankelijk te zijn. Je hebt de minimale eisen (de AA), dat zijn eigenlijk de eisen waar je sowieso aan moet voldoen om goed toegankelijk te zijn. En daarnaast de geavanceerde eisen (de AAA). Deze zijn goed om te doen, maar niet per se verplicht.

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/UMGYaG6.png">

> Hier kan je dus alle ratings zien die zijn gegeven, zoals je hier ziet zijn alle WCAG resultaten voldoende, waardoor deze combinatie goed toegankelijk is. 

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/wEmm5bB.png">

> In dit voorbeeld is alles onvoldoende, waardoor je dus moet kijken naar wanneer de ratio goed is om wel aan deze eisen te voldoen.

### Huisstijlkleuren
Funda heeft natuurlijk zelf [huisstijlkleuren](https://brand.funda.nl/d/d9gw4zTPqYFU/brand-guide#/basics-1/kleur) aangeleverd, alleen zijn deze in de test die ik net heb gedaan niet goed. De combinaties die ik heb gemaakt met de elementen zijn niet goed. 

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/JrBwAIQ.png">

#### Secundaire kleuren
Echter hebben we in de vorige sprint niet verder gekeken naar de primaire kleuren, daarom is het misschien ook een goed idee om naar de secundaire kleuren te kijken van Funda, hoe maken zij daar gebuik van?

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/95ND3vV.png">

## De kleurenanalyse
Allereerst zal ik kleurenanalysetest uitvoeren op de daadwerkelijke website. Hier zie je echter dat de huisstijlkleuren wit en bruin qua toegankelijkheid helemaal niet zo goed bij elkaar passen. Daarom besloot ik om te kijken naar een andere kleur om te ontdekken of dit contrast verbeterd kon worden. 

<img width="358" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/57041014-0f4f-4fe4-98e8-ce2de6d618f0">

Ik probeerde meerdere kleuren uit, maar uiteindelijk koos ik voor bruin. Deze bleek goed te scoren op de kleurentest. Hier zie je dus dat de kleuren wit en bruin wel toegankelijk zijn als ze bij elkaar worden gezet.

<img width="359" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/f6dfb6fd-bb52-4ef9-994f-d29917c625d6">

Tenslotte keek ik nog of de kenmerkende oranje Funda kleur nog gebruikt kon worden om de huisstijl toch redelijk te kunnen behouden. Bruin en oranje zouden qua toegankelijkheid bij elkaar kunnen staan alleen zouden de tekstgroottes hier en daar wat aangepast moeten worden.

<img width="361" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/c6f98485-b3c7-48d0-b9a7-10c6a97328eb">

## The lighthouse test

<img width="400" alt="CCA screenshot 5" src="https://i.imgur.com/EQey5Lo.png">

## Handmatige test 
Ik heb vier verschillende handmatige tests uitgevoerd om te kijken naar de toegankelijkheid van de website. Dit zijn namelijk: de keyboard test, de screenreader test, de interactieve test en de headings en landmark test. Deze testen zullen hieronder uitgelegd worden.

### Keyboard test
Allereerst de keyboard test. Deze scoorde naar mijn mening heel slecht, omdat ik amper ergens naartoe geleid werd vanuit de tab toets. Ik werd eerst naar het hamburgermenu geleid, vervolgens naar de kopjes 'mijn huis' en 'profiel' waarna ik verder nergens anders binnen de website zelf geleid werd. Dit is best wel slecht, want dat betekent dat mensen die niet in staat zijn een muis te gebruiken zichzelf niet op onze website kunnen laten navigeren. 

### Screenreader test
De screenreader test was ook niet helemaal top, omdat de alt teksten van de foto's van de huizen niet heel duidelijk gedefinieerd waren. Zo had het plaatje binnen de eerste kolom bijvoorbeeld de naam 'funda_1' gekregen. Voor mij is het al niet duidelijk wat hiermee bedoeld wordt en laat staan voor iemand die niet kan zien wat er daadwerkelijk staat. Om dit probleem te verhelpen ga ik de alt teksten aanpassen naar: foto_huis1 en foto_huis2 etcetera. 

<img width="477" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/38bb486c-857f-444d-9d38-bbd8c4dd0e2c">

<img width="658" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/8ead6b33-dfe6-431f-a20d-c0378bc74037">

Hieronder zie je hoe de website er nu uitziet in contrast met de oranje banner. Nu is de site qua contrast fijner voor mensen die wellicht geen kleurverschillen kunnen zien of erg slechtziend zijn. 

<img width="947" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/fc0785c8-9c4c-418e-82ae-9298ccdf2170">

### Interactieve elements tests
In dit onderdeel word er gekeken of onderdelen wellicht een goede hover hebben om duidelijk over te komen. Op een website wil je dingen kunnen aanklikken, zoals links en knoppen. Maar hoe weet je wat je kunt aanklikken? Daarvoor zijn "aanknopingspunten" belangrijk. Dit zijn visuele hints die vertellen dat iets aanklikbaar is. Bijvoorbeeld, als je een link ziet, is het handig als die link onderstreept is, zodat je weet dat je erop kunt klikken.

Het is ook belangrijk dat als je met je muis over iets beweegt, je ziet dat het aanklikbaar is. Dat noemen we de "hover-state". Maar dit moet niet alleen voor muizen gelden, want mensen gebruiken ook touchscreens. Dus de aanknopingspunten moeten altijd duidelijk zijn, niet alleen als je er met je muis overheen gaat.

Zie hieronder het verschil wanneer je over de knoppen heen hovert. Doordat de kleur verandert na het hoveren is het voor de gebruiker duidelijk dat er wat gebeurt als je erop klikt.

<img width="653" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/24a374e7-1406-485d-8876-884b6afe79cf">

<img width="623" alt="image" src="https://github.com/saschavanvliet/Leren/assets/144007519/ab3a531b-c505-4e69-9e42-c1962ca89dd5">

### Heading en landmarks tests
Koppen en landmark-elementen zijn als wegwijzers op een website. Ze zorgen voor een logische structuur en helpen mensen met hulpmiddelen zoals screenreaders om de pagina gemakkelijker te begrijpen en te navigeren.

Belangrijke punten:

Koppen (h1-h6) moeten op een logische manier worden gebruikt. Ze geven de hiërarchie van informatie weer. Het is belangrijk dat de visuele stijl van de koppen niet de enige gids is, omdat mensen met visuele beperkingen dit niet kunnen zien.

Landmark-elementen zorgen ervoor dat mensen specifieke delen van de pagina kunnen overslaan. Bijvoorbeeld, het hoofdgedeelte van de pagina () of het navigatiemenu () zijn belangrijke delen. 

In de client website is dit dus niet mogelijk, omdat de tab toets het niet goed doet.

### Wat heb ik verder aangepast in de nieuwe website aan de hand van deze resultaten?
In de vorige sprint zijn er een aantal objecten met een goed contrast, maar er zijn ook genoeg die dit niet goed behouden, daarom is het goed om deze sprint te kijken naar een juist contrast en daarnaast de secundaire kleuren mee te nemen. Zo heb ik bijvoorbeeld de header bruin gemaakt en dit heeft een beter contrast met wit en blauw. Hieronder zie je hoe ik de aanpassingen heb gedaan in de website. 