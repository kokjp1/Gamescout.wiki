# Reflectie Project Tech
Ik reflecteer vanaf week 3 elke week op de ontwikkeling van mijn CMD competenties!

# Week 3
## Oriënteren en begrijpen 👁️
We zitten in de beginfase van ons project dus ben ook ik bezig geweest met het oriënteren. Als eerst ben ik bezig geweest met het oriënteren over de technologieën die mogelijk van pas kunnen komen bij ons project, zoals een API die we kunnen gebruiken "Rawg.io". Dit is een API die aangeroepen kan worden voor game data, we hebben een test api call gemaakt en gekeken welke mogelijkheden er zijn. Zo kunnen we zowel de data overzetten naar ons eigen database, of elke keer wanneer de server opstart een API call maken voor de data. Door een techniek zoals deze te gebruiken ben ik gegroeid in de competentie oriënteren en begrijpen.

Naast het oriënteren in de techniek heb ik mij ook verdiept in de gebruiker, door het opstellen van de verschillende Job stories. Aan de hand van de Job Stories heb ik de behoeftes en wensen van de gebruiker in kaart gebracht, en deze vervolgens vertaald naar verschillende functies die wij kunnen ontwerpen om aan deze behoeftes te voldoen.

## Verbeelden en conceptualiseren 🎨
Deze week heb ik gewerkt aan het concretiseren van de doelgroep om een goed beeld te hebben voor wie we de applicatie gaan maken, en wat ze gaan ervaren. Tot slot had ik James geholpen/input gegeven voor de wireframes van ons design, om ons product te kunnen visualiseren en de gebruikerservaring in kaart te brengen.

# Week 4 
## Prototypen en uitwerken ⚒
Deze week ben ik met name gegroeid in het prototypen en uitwerken. Ik ben bezig geweest met het eerste deel van de prototypeontwikkeling in de backend, het uitwerken van de inlogfunctionaliteit op onze eigen branch en dit vervolgens mergen met de main. Hieronder valt zowel het registreren als inloggen. Het kan nog altijd verfijnd worden, maar we zijn al een heel eind en het is 

De basis van deze functionaliteit hadden we al van de individuele opdrachten, maar ik heb het passend gemaakt, samen met Braham, in ons project. Bij registreren van account komt het in onze database en kunnen de gegevens gebruikt worden om in te loggen. Werken met de database (insert, find) is voor mijn nu duidelijk. Tijdens het registreren/inloggen hebben we ook een aantal errorchecks om foutieve gegevens te voorkomen. Tot slot zijn we bezig geweest met security measures voor onze gebruikergegevens en hebben we de packages xss en bcrypt toegepast, mede back-ender Braham is bezig geweest met xss en ik met bcrypt. Ik heb dan ook geleerd wat xss is en hoe je met bcrypt kan werken, om bcrypt vervolgens toe te passen om de wachtwoorden van onze users te hashen. Zie onderstaand code snippets hiervan.

registerPassword hashen
```js
const hashedPassword = await bcrypt.hash(registeringPassword, saltRounds);
```

Vervolgens gegevens en hashedPassword in database inserten
```js
registeredAccount = await activeCollection.insertOne({
  username: registeringUsername,
  email: registeringEmail,
  password: hashedPassword,
});
```

inlogPassword checken/comparen met database password
```js
const passwordMatch = await bcrypt.compare(formPassword, account.password);
```
</details>

# Week 5
## Prototypen en uitwerken ⚒ 
Deze week ben ik samen met Braham bezig geweest met het uitwerken van ons prototype m.b.t sessions. De andere pagina's zijn nog niet tot stand gekomen dus heb ik er eerst voor gezorgd dat na het inloggen de userID wordt opgeslagen in de session userId. Vervolgens gebruiken we deze sessions userId om te checken of de gebruiker nog ingelogt is. 

Vervolgens ging ik de gebruiker opzoeken in de database. Maar om dit te doen moest ik de string die je krijgt van je sessionId omzetten naar een objectId zodat ik de user in MongoDB kon opzoeken. De standaard methode die aangeraden werd is met "Objectid()" maar deze methode is deprecated sinds nieuwere versies van MongoDB. Hiervoor was ik opzoek gegaan, aan GPT gevraagd en er een nieuwe manier uit. Ik wilde de docent toch even raadplegen. Uiteindelijk kwamen we op een stackoverflow pagina uit die dit probleem aangaf, en kwam eruit dat er sinds kort een nieuwere methode is om dit omzetten te doen. Onderstaand wat stukjes code en de nieuwe methode die ik heb gebruikt;

userId in session storen
```js
req.session.userId = account._id;
```

Check of gebruiker ingelogd is, zo niet log uit error
```js
if (!req.session.userId) {
  return res.render("login.ejs", {
    errorMessageUsernameOrEmail:
      "You have been logged out, please log in again.",
    errorMessagePassword: "",
  });
}
```

Session user string omzetten en zoeken in database
```js
const userId = ObjectId.createFromHexString(req.session.userId);
const user = await activeCollection.findOne({ _id: userId });
```

# Week 6
## Prototypen en uitwerken ⚒ 
Deze week ben ik samen met James bezig geweest met de API van Rawg.io. Allereerst ben ik gaan experimenteren met de api en een fetch call gemaakt om te kijken wat er precies meegeleverd wordt, ook heb ik de documentatie van Rawg bestudeerd. Vervolgens had ik geëxperimenteerd met het weergeven op de EJS template van bepaalde data uit de query. James was bezig met het form en heeft het weergeven van gekozen games a.d.h.v form antwoorden overgenomen.

Simpele API call naar Rawg
```js
const apiKey = process.env.API_KEY;
const response = await fetch(`https://api.rawg.io/api/games?key=${apiKey}`);
```

EJS stukje om verschillende games + info uit de call te weergeven met een forEach    
```ejs
<% games.forEach(game => { %>
  <li>
    <h2><%= game.name %></h2>
    <img
      src="<%= game.background_image %>"
      alt="<%= game.name %>"
      width="300" />
    <p>Released: <%= game.released %></p>
    <p>Platform <%=  %></p>
  </li>
<% }); %>
```
Ik ben hierna gestart met de detailpagina functionaliteit: zodra je op een game klikt je meer info te zien krijgt.
Met map een array maken van de gameId's en vervolgens de eerste uit de array halen
```js
function fetchGameId() {
  const gameIDResults = data.results.map((game) => game.id);
  fetch(`https://api.rawg.io/api/games/${gameIDResults[0]}?key=${apiKey}`);
}
```
# Week 7
## Prototypen en uitwerken ⚒ 
Deze week heb ik mij gestort op de detailpagina en heb ik een start gemaakt aan de bookmarkfunctie. Nadat de resultatenpagina af was ben ik bezig geweest met het kijken hoe ik de detailpagina kon aanpakken. Na wat experimenten kwam ik eruit dat ik via de url die wordt meegegeven de gameID kon ophalen en met de ID weer een API call maken naar Rawg om de rest van de data op te halen voor de details. 

```js 
// check url to get game id
app.get("/game/:id", async (req, res) => {
  const gameId = req.params.id;
  const apiKey = process.env.API_KEY;

  const response = await fetch(`https://api.rawg.io/api/games/${gameId}?key=${apiKey}`);
  const gameDetails = await response.json();
  console.log(response);

  // Fetch screenshots
  const screenshotsResponse = await fetch(`https://api.rawg.io/api/games/${gameId}/screenshots?key=${apiKey}`);
  const screenshots = await screenshotsResponse.json();

  res.render("gameDetails", {
    game: gameDetails,
    screenshots: screenshots.results,
  });
});
```

# Evalueren 🔎
Gedurende het project twijfel ik niet om feedback te vragen/vragen te stellen aan Sonja en Ivo. Ik update waar ik mee bezig ben en vraag feedback over wat de beste aanpak kan zijn en hoe dit vervolgens in zijn werk gaat. Deze feedback is voor mij erg nuttig en ik ga er daarna meteen mee aan de slag, het was ook fijn om gedurende het project te horen dat we de goede kant op gaan met ons prototype en dat we goed bezig waren.

# Samen Ontwerpen 🏓
Om het prototype volledig maken communiceer ik regelmatig met de front-enders en vragen we elkaar om de status van waar we mee bezig zijn. Zo wilde James bijvoorbeeld graag een stukje back-end doen en hebben we dit met elkaar geregeld. Hij nam mijn werk over en ik ging vervolgens verder bouwen op zijn werk. 

Gedurende het project als ik bijvoorbeeld even niet weet waar ik mee bezig kan of juist ergens mee bezig wil, vraag ik mijn teamleden om input/confirmatie en kan ik weer verder. Zoals eerder genoemd ook als ik vast loop of een manier van aanpak te weten wil komen vraag ik het aan de docenten. 

# Georganiseerd ontwerpen 🗃️
<details> <summary> Mijn taken weergegeven op ons projectboard </summary> 
<img src="https://github.com/user-attachments/assets/9df6f443-0453-4a17-b437-cdfc196f6230" width="600">
</details>
Onze projectplanning was opgesteld en vervolgens heb ik al mijn taken neergezet en dit bijgehouden, wanneer de taken af zijn, in progress, of voor de toekomst. Verder is dit een gezamenlijke taakverdeling en kan je de teamleden assignen aan de taak waar ze aan hebben gewerkt. Verder worden de taken opgedeeld in front-end/back-end en op het type taak zoals "functionaliteit". Verder heb ik elke week deze wiki bijgehouden om mijn werkzaamheden (grotendeels prototypen) van elke week bij te houden en te noteren.

Tot slot gaan we ons prototype presenteren, zowel onofficieel aan medestudenten en officieel aan de docenten.

# Vakkundig ontwerpen 🔬
Wij hebben bij ons project gebruik gemaakt van security, wij in de back-end met bijvoorbeeld mijn password hashing en onze xss. Verder zorgen we voor toegankelijkheid, houden we ons allemaal aan dezelfde coding standards en maken we gebruik van ESLint om errors te voorkomen en errors te kunnen oplossen.


