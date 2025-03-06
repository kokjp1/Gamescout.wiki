# Concept bedenken

## Idee bedenken 💭

We kwamen er al redelijk snel achter dat we iets met games wilde doen, omdat we daar alle 4 interesse in hebben. We zijn gaan kijken naar wat voor mogelijkheden er zouden zijn bij een "matching" app voor games. We kwamen daarbij uit op verschillende dingen zoals een soort tinder voor games, maar ook op het idee om gamers bij elkaar te laten komen aan de hand van hun favoriete games. We hebben er uiteindelijk voor gekozen om een product-persoon "match" app te gaan maken in plaats van een persoon-persoon "match" app. 

## Onze app - GameScouter 💡

### Doelgroep 

Elke gamer heeft er wel eens last van, niet weten wat je wilt spelen, of je huidige games zat zijn. Je kan de hele game store afzoeken, in de hoop dat je een leuk spel tegenkomt, maar de kans dat dat goed resultaat oplevert is minimaal. Dus wat ga je dan doen? Je gebruikt GameScouter!

Met GameScouter willen we zowel nieuwe als ervaren gamers van alle leeftijden aanspreken die opzoek zijn naar nieuwe games om te spelen, gebaseerd op hun eigen ingevulde voorkeuren.

GameScouter wordt een app voor gamers. We willen een app maken die gamers helpt met andere games te vinden die ze leuk lijken. In de app kan je aan de hand van filters en search queries allemaal games ontdekken die bij jou wensen aansluiten. In een ideale wereld voegen we ook een profiel functie en een bookmark functie toe, zodat de gebruikers niet alleen onze app gebruiken voor het ontdekken van nieuwe games, maar ook voor het opslaan van games die ze in de toekomst willen spelen.


## GameScouter functies 🎛️

> James heeft de leiding gekregen bij het proces van de vormgeving, omdat hij er enthousiast over is en als hoofdtaak frontender heeft gekozen. 

Idealiter komt er bij deze app meer kijken dan alleen "matchen", zoals een profiel pagina, en misschien zelfs een bookmarks/favorite pages als de tijd het toelaat. We willen ook een splash screen maken en een home page, zodat de app echt voelt als een app en niet alleen als een match functie. We proberen het wel binnen een mate van mogelijkheid te houden, en moeten daarom later nog definitief kijken wat er wel en niet in de app gaat komen. 

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/appwireflow.png" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/sitemap.png" width=45% height=45%>

De flowchart (**links**) laat zien wat de happy flow is voor de gebruiker van onze app. <br>
De sitemap (**rechts**) geeft een beeld van hoe onze routes eruit kunnen gaan zien en welke paginas de app in totaal gaat hebben uiteindelijk

## Techniek ⚙️</>

* `MongoDB` > voor de databases van de gebruikers 
    * Gebruikers toevoegen aan de database (registreren) + Gebruikers valideren via de database (inloggen)

* `Rawg.Io` > API voor de games die we willen gebruiken op onze app
    * https://rawg.io/apidocs

* `Node.Js` > JS Environment > NPM Packages:
    * EJS > Frontend maken 
    * Express > Web Server hosten / accessen
    * MongoDB > MongoDB connecten met de code
    * Nodemon > Server auto-refreshen
    * Dotenv > gevoelige data veilig opslaan/gebruiken
    * Bcrypt > Wachtwoorden versleutelen
    * Hash > Dependency van Bcrypt
    * ESLint > Linter om fouten uit JS te halen
    * ListJS > Makkelijk toegankelijke en dynamische lists maken
    * XSS > Code uit URL/Inputs verwijderen voor je het verwerkt

* `Programmeertalen` > .EJS .CSS .JS .ENV .JSON (.HTML?) 

## Job Stories 📚
### Registreren en inloggen
* Wanneer de gebruiker onze website gaat gebruiken, wil hij eerst een account aan kunnen maken en hiermee kunnen inloggen, zodat hij vaker gebruik kan maken van de site om altijd nieuwe games te vinden.
### Matching functionaliteit
* Wanneer de gebruiker nieuwe games wilt ontdekken, wil hij een matching functie kunnen gebruiken, zodat de gebruiker een goede manier heeft om nieuwe bijpassende games te vinden.
* Wanneer de gebruiker nieuwe games wilt ondekken, wil hij zijn favoriete game genres kunnen kiezen en filteren, zodat hij games kan vinden die onder deze genres vallen.
### Game detailpagina
* Wanneer de gebruiker de gematchde games te zien krijgt, wil hij de mogelijkheid hebben om op een gematchde game te klikken, zodat hij meer te weten kan komen over deze game.
* Wanneer de gebruiker de gematchde games te zien krijgt, wil hij de mogelijkheid hebben om op een gematchde game op te slaan, zodat hij de games op een ander moment kan terugvinden.

## User Story 🙋‍♂️

De gebruiker wil weten welke games er zijn om te spelen en welke games er bij de gebruiker past. (Op deze manier hoeft de gebruiker niet meer te zoeken op google naar leuke games om te spelen). 

De gebruiker komt op onze website, omdat de gebruiker graag een nieuwe game wil tegenkomen om te spelen. 

De website is gebruiksvriendelijk in gebruik en makkelijk te gebruiken voor beginners. 

De gewenste uitkomst van onze website is om de gebruiker een goede game toe te wijzen, waar de gebruiker blij mee is en veel game plezier mee zal hebben.

## Scherm ontwerpen 🖼️
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/schetsen.png" width=90% height=90%>

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher1.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher2.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher3.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher4.jpg" width=45% height=45%>

**Light Mode variant voorbeelden**

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher1white.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher2white.jpg" width=45% height=45%>

## Stylesheet 🎨

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/stylesheetcolors.png">
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/stylesheet.png">