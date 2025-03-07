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
Deze week ben ik met name gegroeid in het prototypen en uitwerken. Ik ben bezig geweest met het eerste deel van de prototypeontwikkeling in de backend, het uitwerken van de inlogfunctionaliteit. Hieronder valt zowel het registreren als inloggen. Het is nog steeds een W.I.P maar we zijn al aardig ver.

De basis van deze functionaliteit hadden we al van de individuele opdrachten, maar ik heb het passend gemaakt, samen met braham, in ons project. Bij registreren van account komt het in onze database en kunnen de gegevens gebruikt worden om in te loggen. Werken met de database (insert, find) is voor mijn nu duidelijk. Tijdens het registreren/inloggen hebben we ook een aantal errorchecks om foutieve gegevens te voorkomen. Verder heb ik geleerd hoe je met bcrypt kan werken en dit toegepast om de wachtwoorden van onze users te hashen.

`const hashedPassword = await bcrypt.hash(registeringPassword, saltRounds);
    registeredAccount = await activeCollection.insertOne({
      username: registeringUsername,
      email: registeringEmail,
      password: hashedPassword,
    });`
`    const passwordMatch = await bcrypt.compare(formPassword, account.password);
    // If the password is incorrect
    if (!passwordMatch) {
      return res.render("login.ejs", {
        errorMessageUsernameOrEmail: "",
        errorMessagePassword: "Incorrect password, please try again.",
      });
    }`
    const passwordMatch = await bcrypt.compare(formPassword, account.password);
    // If the password is incorrect
    if (!passwordMatch) {
      return res.render("login.ejs", {
        errorMessageUsernameOrEmail: "",
        errorMessagePassword: "Incorrect password, please try again.",
      });
    }
