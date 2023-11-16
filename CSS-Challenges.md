## Dit zijn gewoon aantekeningen die gemaakt zijn tijdens de CSS Challenges!

### Week 1

### Week 2

### Week 3

### Week 4 - Positioneren

MOET NOG GOED UITGESCHREVEN WORDEN

Je kan left en top gebruiken, maar ook right en bottom om iets te verplaatsen. Translate is tegenwoordig echter meer gebruikelijk. 
Translate: 1.25em 1.25em;
Transform:translateX(1.25em). Dit laatste is dus meer wiskundig met haakjes.

Absolute betekent iets dat ten opzichte staat van de parent. De parent moet dan wel relatief zijn. SOWIESO NIET STATIC!

Vanaf de top 100% naar beneden wanneer je iets bijvoorbeeld net aan de onderkant wil zetten. Dus exact gelijk. 

Fixed gebruik je wanneer je iets op de vaste plek binnen het scherm wil zetten; dus niet ten opzichte van de parent.

Inset: 0 --> in een keer bottom nul, top nul etc

Position sticky: wanneer iets fixed wordt op een bepaald punt (dus bijv bij een evenementenoverzicht ofzo).

Z-index is driedimensionaal en daarmee kan je dingen op elkaar zetten.

Ul --> unordered list

Ol --> ordered list

Li --> listitem en deze zit in een lijst

Het hele kopje in de hele breedte:
Left:0, right:0

  border-width:0.3em;

  border-color:white;

  border-style:solid; 

overflow --> wanneer er boven een pagina nog iets extra’s is wat je wil verwijderen

  display:flex;

  justify-content:center; x-as

  align-items:center; y-as

backdrop-filter : blur (backdrop staat voor alles wat er bijv. achter de tekst staat binnen bijv een nav)

variabele in css begint met twee streepjes: --

dus bijv: --white

Basic layout bijvoorbeeld goed bij methodisch handelen voor de opdrachtgever.


### Week 5 - Fonts

Google Fonts is gebruikelijk. Echter wanneer je erg veel 'traffic' op je website begint te krijgen moet je wel gaan betalen voor fonts. Nike betaalt 1 miljoen voor een font. We gebruiken binnen css ook @font face. Dit wordt ook veel gebruikt en je leert dus beide te implementeren.

Inspecteren —> netwerk (dit is om een font te kunnen bekijken/overnemen)

Font squirrel —> webfont generator

Truetype —> ttf

'< em >' —> emphasize (de haakjes horen dichter bij em te staan maar dit pakt github niet goed op)

Min content —> zorgt dat dingen onder elkaar komen te staan in een grid

Skew is wanneer je het scheef trekt en wanneer de letters wel recht blijven. Dit is anders dan wanneer je rotate gebruikt.

Pen maken van “live” in de codepen en dan kom je in de code

Transparant wit is bijvoorbeeld fff3

Cursor kan je veranderen naar een plaatje