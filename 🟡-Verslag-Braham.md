# Verslag Braham

## Oriënteren en begrijpen 🤔

* In de eerste week in teamverband heb ik alle benodigde elementen geïnstalleerd en rechtgezet op mijn MacBook en op mijn PC, zodat ik direct te werk kan gaan met het coderen in de backend. 

* Ik heb de MongoDB server opgezet om vervolgens als database te kunnen gebruiken. Ook de koppeling is hierbij opgesteld.

* Microsoft live share bekeken en geinstalleerd om vervolgens in teamverband te kunnen gebruiken. Op deze manier kunnen de teamleden samen aan de code zitten, zonder het steeds te moeten pushen.

* Ik ben gegroeid in de competentie oriënteren en begrijpen, doordat ik API's heb leren gebruiken en heb gekeken welke API er allemaal zijn om te gebruiken voor ons eindproduct. We zijn op de website [Rawg.io](http://rawg.io/) gekomen, maar kwamen erachter dat de website een server error had en moesten toen verder zoeken naar andere mogelijkheden. De dag later werd [Rawq.io](http://rawq.io/) wel online gezet en konden wij als team toch nog [Rawg.io](http://rawg.io/) gebruiken.

## Verbeelden en conceptualiseren 💭

* Ik heb de user story opgesteld om een beter beeld te krijgen wat de gebruiker zou kunnen doen op onze website. Ook wil ik weten wat het doel van de gebruiker zal zijn op de website en of dit behaald kan worden. Aan de hand van ons onderwerp en de needs van de gebruiker heb ik de user story op kunnen stellen. De needs hierin is het verkrijgen van een game aan de hand van de preferentie van de gebruiker en het onderwerp is gaming. Hierbij matchen wij de games aan de gebruiker, zodat de gebruiker direct een game kan vinden die de gebruiker kan spelen.



## Prototype en uitwerken 🧐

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


* Ik heb samen met Justin aan de sessions gewerkt en geëxperimenteerd met de verschillende mogelijkheden om dit toe te passen in ons project. Zelf is het mij niet goed gelukt om de session te implementeren in de code, omdat ik moeite had met het checken van de sessions in de cookies. Achteraf ben ik er wel achtergekomen dat de code die ik gemaakt had wel goed was en wel gebruikt kon worden met de code. Echter hebben ik en Justin beide ervoor gekozen om de code van Justin over te nemen en in de main te verwerken.

* Zelf ben ik opzoek gegaan om de file-size van onze code zo klein mogelijk te maken, zodat de performance van het laden van de code zo snel mogelijk gaat. Dit heb ik gedaan aan de hand van de bpm "Compressions" Deze code heb ik wel succesvol in kunnen laden en de code is nu uitgekomen op 0-1 byte.

* Ik heb gezocht naar de mogelijkheden van de API toepassing in de code. Ik heb de API toepassing wel kunnen vinden, maar hoorde achteraft dat Justin de toepassing al in de code had gezet, waardoor mijn code overbodig was. Hierdoor hebben we de code van Justin overgenomen en wordt er hiermee verder geïmplementeerd. De implementatie kan gedaan worden doormiddel van regels te geven aan de API.


## Evalueren 

* Om na de prestatie van onze website na te gaan heb ik een extension gedownload in VS code. De extension heet Thunder Client. Met deze extension kan ik kijken naar wat de grootte is van het bestand en hoe snel de pagina wordt geladen. Op deze manier heb ik getest of de website een goede prestatie bied op het internet van tegenwoordig.

<details>
<summary>Verkregen resultaten bij de prestatie check</summary>
![image](https://github.com/user-attachments/assets/faa8616c-8e3d-481c-ba2d-c005ec26f430)
![image](https://github.com/user-attachments/assets/0aca1cb0-a2c9-40c9-ab13-c9f210c5ad67)
![image](https://github.com/user-attachments/assets/ad2cf8b4-9bea-4917-9195-887396f557e5)
![image](https://github.com/user-attachments/assets/b53847b0-93a7-47b7-90f7-40264e5eadb0)
![image](https://github.com/user-attachments/assets/d2c6c01d-26a2-4719-a313-8b46d0f78235)
![image](https://github.com/user-attachments/assets/dab4407a-69ea-4951-b802-eb803cc7ec4e)
</details>