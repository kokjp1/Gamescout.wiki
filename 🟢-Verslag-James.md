# Verslag James 

In dit verslag ga ik mijn ontwikkeling in de competenties documenteren tijdens project Tech

📌 https://dlo.mijnhva.nl/content/enforced/124294-CMDLO2/CMDcompetenties2324-2023-04-11.pdf

## 💭 Oriënteren & Begrijpen 

Ik heb een [Technische Analyse](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#techniek-%EF%B8%8F) gedaan om te kijken hoe we het ontwerpprobleem kunnen gaan tacklen. Door uit te werken wat we gaan gebruiken / nodig hebben voor verschillende onderdelen van onze app, krijg ik een beter beeld van het ontwerpprobleem. Deze Technische Analyse heeft mij waardevolle inzichten gebracht over de structuur van de app waardoor ik nu beter weet hoe ik aan de slag kan.

Daarnaast heb ik aan de hand van [Job Stories en een User Story](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#job-stories-) mij ingeleefd in de gebruiker en zijn/haar wensen. Hierdoor heb ik een beter beeld van wat er verwacht wordt van de app en heb ik een beter begrip van het ontwerpprobleem.

## 🎨 Verbeelden & Conceptualiseren

Om de elementen van ons ontwerp duidelijk te maken heb ik een [stylesheet](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#stylesheet-) gemaakt. Deze stylesheet helpt ook met het vertalen van ontwerp naar code. Ik heb bijv. een plugin in figma gebruikt om automatisch mijn CSS :root te laten genereren via mijn stylesheet. 
<details>
<summary>voorbeeld figma plugin / deepseek resultaat</summary>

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

</details>

Daarnaast heb ik [schermen uitgewerkt](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#scherm-ontwerpen-%EF%B8%8F) zodat het coderen en visualiseren van de app makkelijker wordt. Ik heb geleerd dat coderen zonder een voorbeeld (ontworpen schermen) het je veel moeilijker maakt. Als je een richtlijn hebt om vanaf te werken gaat het coderen veel soepeler en is het dus ook leuker. Om op deze schermen te komen heb ik een aantal [schetsen](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#scherm-ontwerpen-%EF%B8%8F) gemaakt van de app / de interacties in de app

Ook heb ik een [Sitemap en een Interaction Flowchart](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#gamescouter-functies-%EF%B8%8F) gemaakt. De sitemap dient het idee van de app duidelijk in kaart te brengen en is een simpel overzicht voor de routes/paginas van de app. De Interaction Flowchart is bedoelt om ons in te leven in de gebruiker, zodat wij kunnen kijken of er oppervlakkige problemen vroegtijdig opgelost kunnen worden. Hiermee houden we vanaf dag 1 de UX in ons hoofd  

## 🔧 Prototypen

Onze app staat [hier](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#onze-app---gamescouter-) uitgelegd. In dit stuk van mijn verslag zal ik bepaalde code laten zien die ik geschreven heb / waar ik aan gewerkt heb. Ik zal daarbij uitleggen wat het doet en wat voor nieuwe technologie/code ik nu ken hierdoor.

### 🔷 Hoofdfunctionaliteit Matching API functie code

Ookal ben ik "officieel" een front-ender, kwam er ook een hoop frontend bij kijken, en toen ben ik uiteindelijk op de een of andere manier toch _**ook**_ heel diep gedoken in de back-end code en heb ik uiteindelijk deze functie geschreven. Wat deze functie in het kort doet; 

Hij haalt de waardes uit een .EJS form en slaat die op in een aantal variabelen. Omdat er ook een optie is om geen jaartal op te geven bij je query, hebben we een If statement om dat op te lossen in de query parameters 

<details>
  <summary><b>Toon code</b></summary>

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
</details>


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



Voor de officiele beoordeling gaan wij ons prototype presenteren aan de andere teams

## ✅ Vakkundig ontwerpen

Onze code is voor zover mogelijk en belangrijk semantisch. We hebben aan de hand van linkjes en comments bronvermeldingen in de code gezet. Waar mogelijk schrijf ik ook via [CSS Nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting/Using_CSS_nesting). Daarnaast hebben we ook als team bepaalde [regels en standaarden](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%93%9C-Github-standards-en-regels) besproken om consistente code te schrijven. Daarnaast heb ik de website zo responsive mogelijk gemaakt via Media Queries, calc() en bijv relatieve waardes (%, em, etc). Ook de CSS :root variabelen zijn uitgebreid gebruikt in onze code om bijv een light-mode functie efficient te kunnen schrijven en consistente waardes te gebruiken voor onze elementen.

Ik zelf heb niet aan de security gewerkt omdat dat een taak was voor de back-end teamleden. Wel heb ik ESLint opgezet en gebruikt om de code regelmatig te checken. Er was wel 1 probleem met ESLint. ESLint kan geen EJS bestanden lezen, waardoor hij bepaalde functies/elementen ziet als "undefined" omdat ze in de EJS allemaal geimporteerd worden. Ik heb dit opgelost door aan ChatGPT te vragen hoe ik ESLint kan forceren om bepaalde dingen te negeren.


# persoonlijke To-Do

Dingen wel echt in de persoonlijke wiki zetten zoals fotos enzo

GitHub projects escht not uitgebreider documenteren

Responsive code tonen bij vakkundig ontwerpen + evt screenshots

Intersection observer toelichten

details voor code snippets niet nodig

Kritische blik zoals bijv. AI negeren of doorvragen


1. Detailpagina stylen en coderen
2. Wiki up daten volgens bovenstaande dingen

later:

3. presentatie voorbereiden 
4. eigen code selecteren om te presenteren
