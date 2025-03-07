# Verslag Braham

* 28 februari 2025
  * Git, node.js en dependency's geinstalleerd op PC, zodat ik ook op mijn PC kan werken aan de opdracht. (vind PC fijner dan Mac werken voor het schrijven van code).
  * MongoDB opgezet voor onze database en gedeeld met teamleden, zodat we allemaal in de database kunnen en elementen toe kunnen voegen of weg kunnen halen.
  * Microsoft live share extensie bekeken en getest, zodat we samen live aan een code kunnen werken. Bijvoorbeeld wanneer we samen op school wat aan moeten passen samen.

Ik ben gegroeid in de competentie... doordat ik mij heb verdiept in API's. Ik heb samen met mijn teamgenoten gekeken naar de mogelijkheden van API's en wat er nodig is om een API werkend te krijgen. Wij zijn erachter gekomen dat er een API key is die je direct kan verbinden met je code. Ook kun je de API key in de database MongoDB gebruiken om de data via MongoDB op te halen.

Verder heb ik onderzoek gedaan naar wat de meest efficiënte en prestatie effectieve manier is van coderen in teamverband. Hierdoor ben ik erachter gekomen dat er een extension beschikbaar is in VS code. Met deze extension kun je live samen coderen. Op deze manier kun je conflicts voorkomen en is er 1 persoon die de branch update. Deze manier van coderen kan toegepast worden op school wanneer we tegelijk code willen aanpassen.



## Week 1 team


### Oriënteren en begrijpen

* In de eerste week in teamverband heb ik alle benodigde elementen geïnstalleerd en rechtgezet op mijn MacBook en op mijn PC, zodat ik direct te werk kan gaan met het coderen in de backend. 

* Ik heb de MongoDB server opgezet om vervolgens als database te kunnen gebruiken. Ook de koppeling is hierbij opgesteld.

* Microsoft live share bekeken en geinstalleerd om vervolgens in teamverband te kunnen gebruiken. Op deze manier kunnen de teamleden samen aan de code zitten, zonder het steeds te moeten pushen.

* Ik ben gegroeid in de competentie oriënteren en begrijpen, doordat ik API's heb leren gebruiken en heb gekeken welke API er allemaal zijn om te gebruiken voor ons eindproduct. We zijn op de website [Rawg.io](http://rawg.io/) gekomen, maar kwamen erachter dat de website een server error had en moesten toen verder zoeken naar andere mogelijkheden. De dag later werd [Rawq.io](http://rawq.io/) wel online gezet en konden wij als team toch nog [Rawg.io](http://rawg.io/) gebruiken.

### Verbeelden en conceptualiseren

* Om een beter beeld te krijgen van wat de gebruiker precies wil en wat er allemaal gedaan kan worden op de website om dit te behalen heb ik een user story opgesteld.



## Week 2 team

### Prototype en uitwerken

* Ik heb een cooldown timer gemaakt dat afgaat als de gebruiker te vaak zijn wachtwoord of gebruikersnaam fout in typt. De code heb ik wel gemaakt met behulp van Copilot, maar is achteraf gecheckt en getest door mij, zodat alles kloppend is.

Nu de code erin staat gemerged met de code van Justin ben ik erachter gekomen dat de cooldown timer niet werkt. Dit is nu aangepast in een comment versie in de “inlogfunctionaliteiten” branch. Hier zal er later nog eens als team naar gekeken worden. Ook zal de nuttigheid hiervan nog bepaald worden.

<details>
<summary>De verkregen cooldown timer code</summary>
// const attempts = {};

// async function passwordCooldown(req, res) {
//   try {
//     const { username, email, password } = req.body;

//     // Check if the email has exceeded the maximum attempts and is still in cooldown
//     if (attempts[email] && attempts[email].cooldown_until > Date.now()) {
//       const cooldownTime = attempts[email].cooldown_until - Date.now();
//       return res.render("login.ejs", {
//         errorMessageEmail: `Too many attempts. Please try again in 30 seconds.`,
//         errorMessagePassword: "",
//       });
//     }

//     // Find the account associated with the provided email
//     const account = await activeCollection.findOne({ email });

//     if (!account) {
//       // If the account doesn't exist, increment the attempt count and set cooldown if necessary
//       if (!attempts[email]) {
//         attempts[email] = { attempts: 0, cooldown_until: 0 };
//       }
//       attempts[email].attempts++;
//       if (attempts[email].attempts >= 4) {
//         attempts[email].cooldown_until = Date.now() + 30000; // 30 seconds cooldown
//       }
//       return res.render("login.ejs", {
//         errorMessageEmail:
//           "We cannot find a user with this email address. If you do not have an account, please register.",
//         errorMessagePassword: "",
//       });
//     }

//     // Check if the password is correct
//     if (account.password !== password) {
//       // If the password is incorrect, increment the attempt count and set cooldown if necessary
//       if (!attempts[email]) {
//         attempts[email] = { attempts: 0, cooldown_until: 0 };
//       }
//       attempts[email].attempts++;
//       if (attempts[email].attempts >= 4) {
//         attempts[email].cooldown_until = Date.now() + 30000; // 30 seconds cooldown
//       }
//       return res.render("login.ejs", {
//         errorMessageEmail: "",
//         errorMessagePassword:
//           'False password, please try again or choose "forgot password"',
//       });
//     }

//     // Check if the username is correct
//     if (account.username !== username) {
//       // If the username is incorrect, increment the attempt count and set cooldown if necessary
//       if (!attempts[username]) {
//         attempts[username] = { attempts: 0, cooldown_until: 0 };
//       }
//       attempts[username].attempts++;
//       if (attempts[username].attempts >= 4) {
//         attempts[username].cooldown_until = Date.now() + 30000; // 30 seconds cooldown
//       }
//       return res.render("login.ejs", {
//         errorMessageEmail: "",
//         errorMessagePassword:
//           'False username, please try again or choose "forgot password"',
//       });
//     }

//     if (
//       account.password === password &&
//       account.username === username &&
//       account.email === email
//     ) {
//       // If the login is successful, reset the attempt count and cooldown
//       attempts[email] = { attempts: 0, cooldown_until: 0 };

//       // Login successful, render success page
//       return res.send(
//         '<img src="https://media.tenor.com/Ex-Vvbuv2DQAAAAM/happy-birthday-celebrate.gif">'
//       );
//     }
//   } catch (error) {
//     console.error(error);
//     res.status(500).send("500: server error");
//   }
// }
</details>