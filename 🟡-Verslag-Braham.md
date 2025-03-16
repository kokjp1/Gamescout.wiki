# Verslag Braham

## Week 3 team

### Oriënteren en begrijpen 🤔

* In de eerste week in teamverband heb ik alle benodigde elementen geïnstalleerd en rechtgezet op mijn MacBook en op mijn PC, zodat ik direct te werk kan gaan met het coderen in de backend. 

* Ik heb de MongoDB server opgezet om vervolgens als database te kunnen gebruiken. Ook de koppeling is hierbij opgesteld.

* Microsoft live share bekeken en geinstalleerd om vervolgens in teamverband te kunnen gebruiken. Op deze manier kunnen de teamleden samen aan de code zitten, zonder het steeds te moeten pushen.

* Ik ben gegroeid in de competentie oriënteren en begrijpen, doordat ik API's heb leren gebruiken en heb gekeken welke API er allemaal zijn om te gebruiken voor ons eindproduct. We zijn op de website [Rawg.io](http://rawg.io/) gekomen, maar kwamen erachter dat de website een server error had en moesten toen verder zoeken naar andere mogelijkheden. De dag later werd [Rawq.io](http://rawq.io/) wel online gezet en konden wij als team toch nog [Rawg.io](http://rawg.io/) gebruiken.

### Verbeelden en conceptualiseren 💭

* Ik heb de user story opgesteld om een beter beeld te krijgen wat de gebruiker zou kunnen doen op onze website. Ook wil ik weten wat het doel van de gebruiker zal zijn op de website en of dit behaald kan worden. Aan de hand van ons onderwerp en de needs van de gebruiker heb ik de user story op kunnen stellen. De needs hierin is het verkrijgen van een game aan de hand van de preferentie van de gebruiker en het onderwerp is gaming. Hierbij matchen wij de games aan de gebruiker, zodat de gebruiker direct een game kan vinden die de gebruiker kan spelen.


## Week 4 team

In deze week zijn we verder gegaan aan onze website en hebben we de inlogfunctionaliteiten stabiel gemaakt. In de les kregen we extra stof over security van de website. Ik was erg geïnteresseerd in het beveiligen van de website, waardoor ik zelf op zoek ben gegaan op NPM naar de modules die in de les verteld werden, om zo de website beter te kunnen beveiligen. Ik heb de beveiliging samen met mijn mede backender aangepakt. Zelf ben ik aan de slag gegaan met xss beveiligen en Justin was aan de slag gegaan met crypt. Met xss kun je de website beveiligen tegen side scripting. Hierdoor kunnen cyber aanvallers geen script uitvoeren op onze website.

### Prototype en uitwerken 🧐

* Ik heb een cooldown timer gemaakt dat afgaat als de gebruiker te vaak zijn wachtwoord of gebruikersnaam fout in typt. De code heb ik wel gemaakt met behulp van Copilot, maar is achteraf gecheckt en getest door mij, zodat alles kloppend is.

Nu de login code erin staat gemerged met de registratie code van Justin ben ik erachter gekomen dat de cooldown timer niet werkt. Dit is nu aangepast in een comment versie in de “inlogfunctionaliteiten” branch. Hier zal er later nog eens als team naar gekeken worden. Ook zal de nuttigheid hiervan nog bepaald worden.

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


## Week 5 team

In deze week hebben we de session toegepast in ons project, zodat de gebruiker in het systeem onthouden wordt. Op deze manier kan er content getoond worden die relevant is voor de gebruiker. Deze sessions code hebben ik en Justin samen geïmplementeerd in het project. Hieruit ben ik niet goed uitkgekomen met de sessions en Justin wel. Hierdoor hebben we besloten om de code van Justin over te nemen in het project en zo voort te zetten. Verder heb ik onderzoek gedaan naar het versnellen van het laadproces. Dit kan behaald worden door de npm "compressions" toe te passen. Met deze nam kun je de file file requests kleiner maken, waardoor er minder hoeveelheden data geladen hoeft te worden.