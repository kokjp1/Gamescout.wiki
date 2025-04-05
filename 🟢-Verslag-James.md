# 💭 Oriënteren & Begrijpen 

Ik heb een Technische Analyse gedaan om te kijken hoe we het ontwerpprobleem kunnen gaan tacklen. Door uit te werken wat we gaan gebruiken / nodig hebben voor verschillende onderdelen van onze app, krijg ik een beter beeld van het ontwerpprobleem. Deze Technische Analyse heeft mij waardevolle inzichten gebracht over de structuur van de app waardoor ik nu beter weet hoe ik aan de slag kan.

### technische analyse
* `MongoDB` > voor de databases van de gebruikers 
    * Gebruikers toevoegen aan de database (registreren) + Gebruikers valideren via de database (inloggen)

* `Rawg.Io` > API voor de games die we willen gebruiken op onze app
    * https://rawg.io/apidocs

* `Node.Js` > JS Environment > NPM Packages:

    * EJS > Frontend maken 
    * Express > Web Server hosten / accessen
    * MongoDB > MongoDB connecten met de code
    * Nodemon > Server auto-refreshen
    * Dotenv > Gevoelige data veilig opslaan/gebruiken
    * Bcrypt > Wachtwoorden versleutelen via hashing (npm hash)
    * Hash > Simpele hashing functionaliteit (voor niet-gevoelige data)
    * ESLint > Linter om fouten uit JS te halen en globale variabelen te beheren
    * ListJS > Makkelijk toegankelijke en dynamische lists maken
    * XSS > Veiligheidsmaatregel tegen cross-site scripting
    * Compression > Responses verkleinen met Gzip voor snellere laadtijden
    * Sessions > Sessies opslaan en beheren voor gebruikerslogin
    * Nodemailer > E-mails versturen vanuit je app (zoals activatiemails of wachtwoordherstel)
    * Passport > Authenticatie met gebruikers, o.a. via Google login


* `Programmeertalen` > .EJS .CSS .JS .ENV .JSON (.HTML?) 

Daarnaast heb ik aan de hand van Job Stories en een User Story mij ingeleefd in de gebruiker en zijn/haar wensen. Hierdoor heb ik een beter beeld van wat er verwacht wordt van de app en heb ik een beter begrip van het ontwerpprobleem.

#### Registreren en inloggen
* Wanneer de gebruiker onze website gaat gebruiken, wil hij eerst een account aan kunnen maken en hiermee kunnen inloggen, zodat hij vaker gebruik kan maken van de site om altijd nieuwe games te vinden.
#### Matching functionaliteit
* Wanneer de gebruiker nieuwe games wilt ontdekken, wil hij een matching functie kunnen gebruiken, zodat de gebruiker een goede manier heeft om nieuwe bijpassende games te vinden.
* Wanneer de gebruiker nieuwe games wilt ondekken, wil hij zijn favoriete game genres kunnen kiezen en filteren, zodat hij games kan vinden die onder deze genres vallen.
#### Game detailpagina
* Wanneer de gebruiker de gematchde games te zien krijgt, wil hij de mogelijkheid hebben om op een gematchde game te klikken, zodat hij meer te weten kan komen over deze game.
* Wanneer de gebruiker de gematchde games te zien krijgt, wil hij de mogelijkheid hebben om op een gematchde game op te slaan, zodat hij de games op een ander moment kan terugvinden.



## 🎨 Verbeelden & Conceptualiseren

Om de elementen van ons ontwerp duidelijk te maken heb ik een stylesheet gemaakt. Deze stylesheet helpt ook met het vertalen van ontwerp naar code. Ik heb bijv. een plugin in figma gebruikt om automatisch mijn CSS :root te laten genereren via mijn stylesheet. 

**stylesheet**

<img src="https://github.com/kokjp1/ProjectTech/raw/main/.wiki-images/stylesheetcolors.png" width="45%">
<img src="https://github.com/kokjp1/ProjectTech/raw/main/.wiki-images/stylesheet.png" width="45%">

**figma plugin / deepseek resultaat**

    :root{
    /* ==================== */
    /* Color Palette */
    /* ==================== */
    --color-primary: #e54b75;
    --color-primary-dark: #b02a4d;
    --color-primary-light: #ff6a93;
    --color-secondary: #ce6f89;
    --color-accent: #ef9cb2;
  
    --color-gray-dark: #23242a;
    --color-gray-medium: #696969;
    --color-gray-light: #bebebe;
    --color-gray-very-light: #dcdcdc;
  
    --color-text: white;
    --color-text-muted: #a09dab;
    --color-text-dark: var(--color-gray-dark);
  
    --color-border: #8f8f8f;
    --color-border-light: #a4a4a4;
  
    --color-error: #ff3a3a;
    --color-error-light: #ffabab;
  
    --color-background-transparent: rgba(255, 255, 255, 0.15);
    --color-background-semi-transparent: rgba(255, 255, 255, 0.675);
    --color-background-blur: rgba(169, 169, 169, 0.75);

    /* ==================== */
    /* Gradients */
    /* ==================== */
    --gradient-primary: linear-gradient(
    90deg, 
    rgba(169, 169, 169, 0.85) 0%, 
    rgba(200, 120, 142, 0.85) 70%, 
    rgba(233, 116, 148, 0.85) 100%
    );
  
    --gradient-primary-hover: linear-gradient(
    90deg, 
    rgba(169, 169, 169, 0.9) 0%, 
    rgba(200, 120, 142, 0.9) 70%, 
    rgba(233, 116, 148, 0.9) 100%
    );
  
    --gradient-radial: radial-gradient(
    circle, 
    rgba(233, 116, 148, 1) 40%, 
    rgba(169, 169, 169, 1) 100%
    );

    /* ==================== */
    /* Typography */
    /* ==================== */
    --font-family: "SF Pro Text", sans-serif;
    --font-family-alt: "Inter", sans-serif;
  
    --font-weight-light: 300;
    --font-weight-regular: 400;
    --font-weight-medium: 500;
    --font-weight-semibold: 600;
    --font-weight-bold: 700;
    --font-weight-heavy: 800;
  
    --font-size-xs: 0.85em;
    --font-size-sm: 1em;
    --font-size-md: 1.15em;
    --font-size-lg: 1.25em;
    --font-size-xl: 1.5em;
    --font-size-xxl: 2em;
    --font-size-xxxl: 3em;
    --font-size-giant: 9.5em;
  
    --line-height-tight: 1;
    --line-height-normal: 1.4;
    --line-height-loose: 1.6;

    /* ==================== */
    /* Effects */
    /* ==================== */
    --blur-amount: blur(6.7px);
    --shadow-sm: 0 0 0.5em rgba(0, 0, 0, 0.25);
    --shadow-md: 0 0.5em 1em rgba(0, 0, 0, 0.2);
    --shadow-lg: 0px 0px 60px 1px var(--color-primary);
    --shadow-input-thumb: 0 0 0.85em 0.25em var(--color-primary-light);
  
    /* ==================== */
    /* Borders */
    /* ==================== */
    --border-radius-sm: 0.25em;
    --border-radius-md: 0.35em;
    --border-radius-lg: 0.5em;
    --border-radius-xl: 0.75em;
  
    --border-width-thin: 0.1em;
    --border-width-regular: 0.125em;
    --border-width-thick: 0.15em;
    --border-width-xthick: 0.2em;
    --border-width-xxthick: 0.225em;
    }

    /* gegenereerd a.d.h.v. Deepseek */


Daarnaast heb ik schermen uitgewerkt zodat het coderen en visualiseren van de app makkelijker wordt. Ik heb geleerd dat coderen zonder een voorbeeld (ontworpen schermen) het je veel moeilijker maakt. Als je een richtlijn hebt om vanaf te werken gaat het coderen veel soepeler en is het dus ook leuker. Om op deze schermen te komen heb ik een aantal schetsen gemaakt van de app / de interacties in de app

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/schetsen.png" width=90% height=90%>

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher1.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher2.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher3.jpg" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/gamematcher4.jpg" width=45% height=45%>

Ook heb ik een Sitemap en een Interaction Flowchart gemaakt. De sitemap dient het idee van de app duidelijk in kaart te brengen en is een simpel overzicht voor de routes/paginas van de app. De Interaction Flowchart is bedoelt om ons in te leven in de gebruiker, zodat wij kunnen kijken of er oppervlakkige problemen vroegtijdig opgelost kunnen worden. Hiermee houden we vanaf dag 1 de UX in ons hoofd  

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/appwireflow.png" width=45% height=45%>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/sitemap.png" width=45% height=45%>

## 🔧 Prototypen

In dit stuk van mijn verslag zal ik bepaalde code laten zien die ik geschreven heb / waar ik aan gewerkt heb.

### 🔷 Hoofdfunctionaliteit Matching API functie code

Ookal ben ik "officieel" een front-ender, kwam er ook een hoop frontend bij kijken, en toen ben ik uiteindelijk op de een of andere manier toch _**ook**_ heel diep gedoken in de back-end code en heb ik uiteindelijk deze functie geschreven. Wat deze functie in het kort doet; 

Hij haalt de waardes uit een .EJS form en slaat die op in een aantal variabelen. Omdat er ook een optie is om geen jaartal op te geven bij je query, hebben we een If statement om dat op te lossen in de query parameters 
  ```javascript

  app.post("/gameFinderForm", gameFormHandler);

  async function gameFormHandler(req, res) {
    const { release_date, genre, platform, multiplayerSingleplayer, noLimit } =
      req.body;

    let gameReleaseDate;

    if (noLimit) {
      gameReleaseDate = "2000-01-01,2025-12-31";
    } else {
      gameReleaseDate = `${release_date}-01-01,${release_date}-12-31`;
    }
    const gameGenres = genre.join(",");
    const gamePlatform = platform;
    const gameMultiplayerSingleplayer = multiplayerSingleplayer;
    const apiKey = process.env.API_KEY;

    console.log(
      "Fetching games for:",
      gameReleaseDate,
      gameGenres,
      gamePlatform,
      gameMultiplayerSingleplayer
    );

    const response = await fetch(
      `https://api.rawg.io/api/games 
       key=${apiKey}&dates=${gameReleaseDate}&genres=${gameGenres}&platforms=${gamePlatform}&tags=${gameMultiplayerSingleplayer}`
    );

    const data = await response.json();

    // console.log(data.results)
    console.log(
      `https://api.rawg.io/api/games? 
       key=${apiKey}&dates=${gameReleaseDate}&genres=${gameGenres}&platforms=${gamePlatform}&multiplayer=${gameMultiplayerSingleplayer}`
    );

    res.render("results.ejs", { games: data.results });
  }
```
List.JS Sorteerfunctie
```javascript
document.addEventListener("DOMContentLoaded", function () {
  const sortButton = document.querySelector(".sort-button");
  const gameList = new List("game-list", {
    valueNames: ["name", "released", "rating"]
  });

  updateSortButton();

  document.getElementById("sort-A-Z-ascending").onclick = function() {
    gameList.sort("name", { order: "asc" });
    resetAnimations();
    updateSortButton("Sort by: A-Z");
  };

  function updateSortButton(text = "Sort by:") {
    sortButton.textContent = text;
  }
```
EJS Templating
```html
<div id="tags">
     <p>Released: <br /><%= game.released %></p>
     <p>Rating: <br /><%= game.rating %></p>
     <p>Genres: <br /><%= game.genres.map(genre => genre.name).join(", ") %></p>
     <p>Metacritic score: <br /><%= game.metacritic || 'Geen metacritic score.' %></p>
</div>
```
## 🤔 Evalueren

Tijdens de lessen probeer ik nuttige vragen te stellen en mijn docenten te betrekken in ons project. Ook vraag ik geregeld Ivo & Sonja om hulp bij mijn code / ons project, waardoor zij ook een kijkje krijgen in waar wij mee bezig zijn. Vaak komt hier dan ook nog andere nuttige feedback uit naast de vraag die ik eerst stelde. Ook krijg ik/wij vaak nog even een bevestiging dat we goed op weg zijn, wat mij persoonlijk motiveert om verder te werken. Ook laat dit de ontvangen feedback nog wat "completer" klinken, omdat je niet alleen de verbeterpunten te horen krijgt, maar ook wat er al goed gaat.

## 👥 Samen ontwerpen

Ik vraag ook geregeld een Back-Ender in ons team te kijken naar de Front-End Code als ik ergens niet uit kom, of als ik ergens over twijfel. Door op deze manier mijn teamgenoten te betrekken in mijn werk voelt het minder als een harde grens tussen back- en frontend maar meer als 1 geheel. Ook kan ik me hierdoor toch nog uitgebreid bezig houden met de back-end, wat ik erg leuk en interessant vind. 

## 🗃️ Georganiseerd ontwerpen

https://github.com/users/kokjp1/projects/8/views/1

<details> <summary> demonstratie van Ons Github Project (Mijn taken highlighted) </summary> 

<img src="https://github.com/user-attachments/assets/062d2c43-b067-46f3-808b-99becdb6184e" width="500">

</details>

Ik heb voor ons team een Github Project opgezet. Hiermee hopen we georganiseerder te werken. Ook is dit een makkelijke manier om ideeen bij te houden voor in de toekomst, en een gezamenlijke taakverdeling bij te houden. We kunnen hier onze taken bij houden die in progress zijn, of bijv. al klaar zijn. Dit is ook handig om bijv neer te zetten wie aan wat heeft gewerkt, zodat het ook duidelijk is dat de back-end en front-end elkaar helpen of samenwerken. 

Daarnaast hou ik natuurlijk ook dit verslag bij waarin ik documenteer hoe ik me aan het ontwikkelen ben en wat ik allemaal doe tijdens dit project. Bij elke competentie vertel ik wat ik gedaan heb m.b.t. deze competentie en hoe ik er bijv. in ben gegroeid. 

## 👔 Professioneel ontwerpen

### AI / Voor mijzelf nadenken

Tijdens het werken aan onze app, ben ik een aantal keer tegen hetzelfde probleem aangelopen. Ik probeer nuttig gebruik te maken van AI, maar AI geeft me ook vaak genoeg overbodige code. Ik heb er daarom van tijd tot tijd expres voor gekozen om iets niet uit te werken als ik het niet snapt, of het gevoel heb dat AI incorrecte/onnodige code genereert. Aan de andere kant, als ik het idee heb dat ik dit wel echt kan gebruiken of snappen, vraag ik door. Ik blijf dan doorvragen tot het dusdanig versimpeld is, dat ik het idee heb dat de code goed zou passen tussen mijn code. Daarnaast zorgt dit er ook voor dat ik het beter snap.

Een ander dilemma wat ik tegen gekomen ben tijdens het programmeren was Intersection observers. Ik wilde een animatie per resultaat op de resultatenpagina. Ik twijfelde of een intersection observer wel handig was, omdat (voor zover ik weet) alle resultaten wel meteen ingeladen worden, maar pas weergegeven worden als ze in beeld zijn. Dus om performance mee te nemen vroeg ik aan AI of er een alternatief voor was. Vervolgens kwam AI met een javascript functie met een loop en een lazy-loading style oplossing. Ik besloot dat dit het niet waard was om te implementeren, omdat een intersection observer een stuk minder code vereist, en weinig tot geen impact had op de performance van onze site. 

### Presenteren

Elke week hebben we een feedback gesprek om te kijken hoe het ervoor staat met ons project. Ik heb tijdens de meeste presentaties de taak op mij genomen om onze site te presenteren aan Ivo / Andere teams. Uit deze feedbackgesprekken heb ik nuttige informatie en validatie gehaald voor ons project.

Voor de officiele beoordeling gaan wij ons prototype presenteren aan Ivo & Sonja. Tijdens deze presentatie zal ik de app volledig demonstreren. Daarnaast zal iedereen stukken van zijn eigen code presenteren/uitleggen, om niet alleen te laten zien wat we gemaakt hebben maar ook *hoe* we het gemaakt hebben

## ✅ Vakkundig ontwerpen

Onze code is voor zover mogelijk en belangrijk semantisch. We hebben aan de hand van linkjes en comments bronvermeldingen in de code gezet. Waar mogelijk schrijf ik ook via [CSS Nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting/Using_CSS_nesting). Daarnaast hebben we ook als team bepaalde regels en standaarden besproken om consistente code te schrijven. Daarnaast heb ik de website zo responsive mogelijk gemaakt via Media Queries, calc() en bijv relatieve waardes (%, em, etc). Ook de CSS :root variabelen zijn uitgebreid gebruikt in onze code om bijv een light-mode functie efficient te kunnen schrijven en consistente waardes te gebruiken voor onze elementen.

Voorbeelden responsive code;

```css
/*Scalende Font size*/
font-size: calc(var(--font-size-xxl) + 1.5vw);
```
```css
/*Op telefoon -> verander row naar column*/
@media (max-width: 768px) {
  .bestResults {
    flex-direction: column;
    article.bestResult {
      flex-direction: column;
  } 
}
```
```css
/*Responsive font sizes*/
font-size: clamp(1.5rem, 3vw + 1rem, 3em);
```
```css
/*Scaling swiper carousel*/
section {
  width: calc(60% - 25%);
  max-width: 1200px;
  height: 40vw;
  max-height: 1200px;
}
```
Ik zelf heb niet aan de security gewerkt omdat dat een taak was voor de back-end teamleden. Wel heb ik ESLint opgezet en gebruikt om de code regelmatig te checken. Er was wel 1 probleem met ESLint. ESLint kan geen EJS bestanden lezen, waardoor hij bepaalde functies/elementen ziet als "undefined" omdat ze in de EJS allemaal geimporteerd worden. Ik heb dit opgelost door aan ChatGPT te vragen hoe ik ESLint kan forceren om bepaalde dingen te negeren.

Nog meer responsiveness (screenshots)

<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/ResponsiveIOS1.png" width="15%">
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/ResponsivePC1.png" width="50%"><br>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/ResponsiveIOS2.png" width="15%">
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/ResponsivePC2.png" width="50%"><br>
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/ResponsiveIOS3.png" width="15%">
<img src="https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/ResponsivePC3.png" width="50%">