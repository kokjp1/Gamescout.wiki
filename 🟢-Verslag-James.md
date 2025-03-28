# Verslag James 

In dit verslag ga ik mijn ontwikkeling in de competenties documenteren tijdens project Tech

📌 https://dlo.mijnhva.nl/content/enforced/124294-CMDLO2/CMDcompetenties2324-2023-04-11.pdf

## 💭 Oriënteren & Begrijpen 

Ik heb een [Technische Analyse](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#techniek-%EF%B8%8F) gedaan om te kijken hoe we het ontwerpprobleem kunnen gaan tacklen. Door uit te werken wat we gaan gebruiken / nodig hebben voor verschillende onderdelen van onze app, krijg ik een beter beeld van het ontwerpprobleem. Deze Technische Analyse heeft mij waardevolle inzichten gebracht over de structuur van de app waardoor ik nu beter weet hoe ik aan de slag kan.

Daarnaast heb ik aan de hand van [Job Stories en een User Story](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#job-stories-) mij ingeleefd in de gebruiker en zijn/haar wensen. Hierdoor heb ik een beter beeld van wat er verwacht wordt van de app en heb ik een beter begrip van het ontwerpprobleem.

## 🎨 Verbeelden & Conceptualiseren

Om de elementen van ons ontwerp duidelijk te maken heb ik een [stylesheet](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#stylesheet-) gemaakt. Deze stylesheet helpt ook met het vertalen van ontwerp naar code. Ik heb bijv. een plugin in figma gebruikt om automatisch mijn CSS :root te laten genereren via mijn stylesheet. 
<details>
<summary>voorbeeld figma plugin resultaat</summary>

    :root{
    /* Colors */
    --input-field-fill: rgba(217, 217, 217, 0.2);
    --input-field-stroke: #8f8f8f;
    --primary-gray: #23242a;
    --link-url: #f75c87;
    --primary-pink: #e54b75;
    --primary-button-fill: #e54b75;
    --primary-button-stroke: #ff6a93;
    --secondary-button-stroke: #c71f4d;
    --menu-active-unavailable: #696969;
    --menu-hover: #bebebe;
    --menu-hover-icon: #e54b75;
    --menu-text: #23242a;
    --menu-container: rgba(255, 255, 255, 0.4);
  
    /* Fonts */
    --font-primary: "SF Pro Text", sans-serif;
    --font-secondary: "Inter", sans-serif;
  
    --title-size: 4.5em;
    --h1-size: 3em;
    --h1-line-height: 6em;
    --h2-size: 2em;
    --h3-size: 1.5em;
    --h3-line-height: 6em;
    --subtext-size: 2em;
    --menu-size: 2em;
    --button-size: 2em;
    --input-placeholder-size: 1.5em;
    --input-label-size: 1.5em;
    --link-url-text-size: 1.5em;
    --test-size: 1em;
  
    /* Effects */
    --menu-backdrop-blur: blur(1.5em);
    --menu-box-shadow: 0px 0px 0.5em rgba(0, 0, 0, 0.25);

</details>

Daarnaast heb ik [schermen uitgewerkt](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#scherm-ontwerpen-%EF%B8%8F) zodat het coderen en visualiseren van de app makkelijker wordt. Ik heb geleerd dat coderen zonder een voorbeeld (ontworpen schermen) het je veel moeilijker maakt. Als je een richtlijn hebt om vanaf te werken gaat het coderen veel soepeler en is het dus ook leuker. Om op deze schermen te komen heb ik een aantal [schetsen](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#scherm-ontwerpen-%EF%B8%8F) gemaakt van de app / de interacties in de app

Ook heb ik een [Sitemap en een Interaction Flowchart](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#gamescouter-functies-%EF%B8%8F) gemaakt. De sitemap dient het idee van de app duidelijk in kaart te brengen en is een simpel overzicht voor de routes/paginas van de app. De Interaction Flowchart is bedoelt om ons in te leven in de gebruiker, zodat wij kunnen kijken of er oppervlakkige problemen vroegtijdig opgelost kunnen worden. Hiermee houden we vanaf dag 1 de UX in ons hoofd  

## 🔧 Prototypen

Onze app staat [hier](https://github.com/kokjp1/ProjectTech/wiki/%F0%9F%92%AD-Conceptualisering#onze-app---gamescouter-) uitgelegd. In dit stuk van mijn verslag zal ik bepaalde code laten zien die ik geschreven heb / waar ik aan gewerkt heb. Ik zal daarbij uitleggen wat het doet en wat voor nieuwe technologie/code ik nu ken hierdoor.

### Hoofdfunctionaliteit Matching API functie code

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