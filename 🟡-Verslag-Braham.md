# Verslag Braham

* In dit verslag zal ik reflecteren op wat ik heb gedaan door te kijken naar de ontwikkeling die ik heb gedaan tijdens dit project. De groei in mijn ontwikkeling documenteer ik aan de hand van de competenties.

https://dlo.mijnhva.nl/content/enforced/124294-CMDLO2/CMDcompetenties2324-2023-04-11.pdf

## Oriënteren en begrijpen 🤔

* In de eerste week in teamverband heb ik alle benodigde elementen geïnstalleerd en rechtgezet op mijn MacBook en op mijn PC, zodat ik direct te werk kan gaan met het coderen in de backend. 

* De MongoDB server is opgezet en kan gebruikt worden als database. Ook de koppeling met de nodeJS is opgesteld

* Microsoft live share bekeken en geinstalleerd om vervolgens in teamverband te kunnen gebruiken. Op deze manier kunnen de teamleden samen aan de code zitten, zonder het steeds te moeten pushen.

* Ik ben gegroeid in de competentie oriënteren en begrijpen, doordat ik API's heb leren gebruiken en heb gekeken welke API er allemaal zijn om te gebruiken voor ons eindproduct. We zijn op de website [Rawg.io](http://rawg.io/) gekomen, maar kwamen erachter dat de website een server error had en moesten toen verder zoeken naar andere mogelijkheden. De dag later werd [Rawq.io](http://rawq.io/) wel online gezet en konden wij als team toch nog [Rawg.io](http://rawg.io/) gebruiken.

## Verbeelden en conceptualiseren 💭

* Om een beter beeld te krijgen van de doelen van de gebruiker op de website heb ik een user story opgesteld. Met deze user story kan de haalbaarheid van de gebruikersdoelen achterhaald worden. De user story heb ik opgesteld aan de hand van het ontwerp, dat opgesteld is door James, en door de needs van de gebruiker. De user needs bij onze website is de gebruiker matchen met de game die het beste bij de gebruiker past. Hierin stellen we aan de hand van een aantal vragen die over het onderwerp (gaming) gaan een lijst aan games op die het beste passen bij de voorkeur van de gebruiker. Deze lijst aan games wordt opgehaald uit de API.



## Prototype en uitwerken 🧐

### Algemene werkzaamheden

* In de backend heb ik mij over het algemeen bezig gehouden met: Node, routes en error handling. 

  * Node heb ik gebruikt om bepaalde packages (npm packages) te downloaden. Met deze packages kunnen er nieuwe functionaliteiten ontworpen worden.

  * Met de routes zijn er nieuwe pagina's opgesteld en verbonden met elkaar, zodat de pagina's geen error ondervinden bij het zoeken van de pagina in de url.

  * De error handling is belangrijk om te doen, zo kan er achterhaald worden wat er fout gaat als de website bijvoorbeeld niet laad of als er een verkeerde url wordt gezocht die niet bestaat.

### Functionaliteiten

* Ik heb een cooldown timer gemaakt dat afgaat als de gebruiker te vaak zijn wachtwoord of gebruikersnaam fout in typt. De code heb ik wel gemaakt met behulp van Copilot, maar is achteraf gecheckt en getest door mij, zodat alles kloppend is.

* Om de veiligheid en het aantal functionaliteiten te verbeteren heb ik ervoor gekozen om mij te verdiepen in de 'cooldown timer' functie. Deze functie houdt in dat de gebruiker een bepaald aantal keer het wachtwoord verkeerd in mag toetsen. Als het aantal foute wachtwoorden wordt overschreden dan moet de gebruiker wachten (de cooldown timer). Na de verstreken tijd krijgt de gebruiker nog een kans om het wachtwoord goed in te vullen. 

 * Om deze functionaliteit te maken heb ik gebruik gemaakt van copilot extension in VS code. De gemaakte code heb ik achteraf gecheckt en heb de localhost ook gecheckt op de browser. Deze cooldown timer was hier wel goed werkend. Wel bleek deze toepassing teveel errors te genereren bij het toepassen van meer andere functionaliteiten. Zo bleek de timer heel vaak direct te refreshen bij de website refresh. Ook kon je gewoon direct inloggen op de pagina tijdens de cooldown. Samen met het team hebben we besloten om deze functie te verwijderen. Inplaats van deze functie hebben we ervoor gekozen om andere functionaliteiten te verbeteren en ware security improvements toe te passen bij het inloggen. 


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


* Om ervoor te zorgen dat de website de gegevens van de gebruiker bewaard en ook kan onthouden welke gegevens er getoond moeten worden is er onderzoek gedaan naar de methode hiernaar. We zijn er snel achter gekomen dat de cookies een element is dat nodig is op de website om gegevens te kunnen bewaren en te laten zien. De cookies kan worden opgehaald doormiddel van de npm “sessions”. Met deze npm kan de cookie geactiveerd worden en kunnen er regels mee gegeven worden aan de sessions, zodat er bepaalde ingangseisen worden gesteld. Zo kan er bijvoorbeeld ingesteld worden dat de gebruiker in 1 minuut uitgelogd wordt van de website, doordat de cookies de page reset. 

* De sessions heb ik samen met Justin in de backend toegepast in het project. Ik en Justin zijn zelf opzoek gegaan naar mogelijkheden van het toepassen van sessions. Hieruit is gebleken dat Justin de juiste code eerder had gevonden. We hebben de code van Justin overgenomen en een aantal regels in de code verwerkt, zodat de cookies niet na 5 minuten reset en de gebruiker zijn gegevens niet verliest.


* Nu de sessions werkend is er gekeken naar het verbeteren van de laad snelheid van de website. Deze laad snelheid kan worden verkleind, door gebruik van kleinere file formaten. Zoals bij plaatjes. Ook het aantal code zo kort en krachtig houden helpt hierbij. Toch was ik nog opzoek naar een manier om de website nog sneller te laden. Om dit te kunnen bepalen heb ik gekeken naar de npm "Compressions". Met deze npm kan de file size verkleind worden, doordat compressions de files compressed naar een kleiner formaat. Deze functie heb ik verwerkt in de code en kwam erachter dat de npm de file size juist vergroot. Dit was niet de bedoeling. Ik ben hierdoor verder gaan onderzoeken in de code en gaan kijken naar wat er mis kan zijn. Ik heb ook dit ook verder getest met de code en zonder de code. Ik ben erachter gekomen dat als de code voor de npm niet wordt gebruikt, maar wel de npm require wordt aangegeven in de code dat de file size verkleind tot een formaat van 0-1 byte per pagina. Dit is enorm laag. Hierdoor heb ik de code weggehaald, maar heb wel de require compression behouden, zodat de performance optimaal blijft.

<details> <summary> Performance test </summary>

![image](https://github.com/user-attachments/assets/42ca10ca-8959-4de4-bc43-03559e96d2fd)
![image](https://github.com/user-attachments/assets/76bffa24-db45-43fc-96e4-c36b2559cf7b)


</details>

* Ik heb gezocht naar de mogelijkheden van de API toepassing in de code. Ik heb de API toepassing wel kunnen vinden, maar hoorde achteraft dat Justin de toepassing al in de code had gezet, waardoor mijn code overbodig was. Hierdoor hebben we de code van Justin overgenomen en wordt er hiermee verder geïmplementeerd. De implementatie kan gedaan worden doormiddel van regels te geven aan de API.

* Zelf ben ik gaan experimenteren met de forget password pagina. Dit is een pagina waarop het wachtwoord van de gebruiker opnieuw ingesteld kan worden, als de gebruiker het wachtwoord niet meer weet. Op deze manier wordt er gezorgd voor een uitweg als de gebruiker vast zit. Ik heb veel onderzoek gedaan naar hoe ik de wachtwoord kan laten resetten. De meest veilige manier om dit te doen is door een OTP te sturen naar het e-mailadres dat bekend is bij de database. Deze e-mail krijgt vervolgens een OTP (One Time Password). Met deze OTP kan het wachtwoord reset worden en kan de gebruiker weer inloggen zonder dat de gebruiker opnieuw alles in moet stellen voor een nieuw account.

Hieronder staat de code weergegeven voor het doorvoeren van de OTP om het wachtwoord te resetten. Ik ben hier best wel lang mee bezig geweest, omdat er veel manieren zijn om de OTP op te kunnen halen. Zo werd er bijvoorbeeld op internet gezegd om Mongoose te gebruiken en crypto. Deze NPM zijn mij onduidelijk, waardoor ik opzoek ging naar een andere manier om de code erin te verwerken. Dit is mij uiteindelijk gelukt.

Na het invoeren van de code, kwam ik een probleem tegen. Dit probleem had te maken met een server error na het versturen van de OTP. Dit probleem heb ik op kunnen lossen door de parser (deze stuurt alle requests en response door) boven de code te plaatsen, zodat dit als eerst wordt gelezen door de server.

<details>
<summary>De gebruikte code</summary>
const transporter = nodemailer.createTransport({
  host: 'smtp.gmail.com',
  port: 587,
  secure: false,
  requireTLS: true,
  auth: {
    user: process.env.EMAIL_USERNAME,
    pass: process.env.APP_PASSWORD,
  },
});


function generateOTP() {
  return Math.floor(100000 + Math.random() * 900000).toString();
}

app.post('/forget', async (req, res) => {
  const { email } = req.body; 
  const otp = generateOTP();

  const mailOptions = {
    to: email,
    from: process.env.EMAIL,
    subject: 'Your OTP for Password Reset',
    text: `Your OTP is: ${otp}. It is valid for 5 minutes.`,
  };

  try {
    await transporter.sendMail(mailOptions);
    req.session.otp = otp; 
    res.render('resetPassword.ejs', { otp }); 
  } catch (error) {
    console.error('Error sending OTP:', error);
    res.status(500).json({ message: 'Failed to send OTP. Please try again.' });
  }
});



app.get('/forget', (_, res) => {
  res.render('forget.ejs', {
  });
});




app.get('/resetPassword', (_, res) => {
  res.render('resetPassword.ejs');
});

app.post('/resetPassword', async (req, res) => {
  const { newPassword, confirmPassword, otp } = req.body;

  // Check if the OTP matches
  if (otp !== req.session.otp) {
    return res.status(400).json({ message: 'Invalid OTP. Please try again.' });
  }

  // Proceed with password update logic
  if (newPassword !== confirmPassword) {
    return res.status(400).json({ message: 'Passwords do not match.' });
  }

  const hashedPassword = await bcrypt.hash(newPassword, 10);
  // Update the user's password in the database (assuming user ID is stored in session)
  await activeCollection.updateOne(
    { _id: ObjectId(req.session.userId) },
    { $set: { password: hashedPassword } }
  );

  // Clear the OTP from the session
  delete req.session.otp;

  res.status(200).json({ message: 'Password has been reset successfully.' });
});
</details>

* Om mijzelf verder te verdiepen in het project ben ik gaan denken in wat andere websites hebben dat de webstie speciaal maakt. Ik ben vooral gaan focussen op de login pagina van websites. Deze login pagina's waren goed toegankelijk om in te loggen en ook nog goed beveiligd te gelijk. In het project zijn al veel veiligheidsmaatregelen getroffen om de hackers een stap voor te zijn. Hierdoor ben ik gaan kijken naar de toegankelijkheid van de website en heb gekeken naar de inlog manieren van websites. Zo zag ik bij best veel websites (inclusief github zelf) dat je met een eerder gemaakt account van een groot bedrijf kan inloggen. Zo kun je google gebruiken om jezelf direct in te loggen op de website. Deze toegankelijkheid heb ik ook geprobeerd om te maken. Zo heb ik in Google cloud een project opgestart. In dit project heb ik de authenticatie van google gekoppeld aan de url van het project. Daarnaast heb ik ook een aantal keys verkregen die ik nodig heb om het project en google met elkaar te verbinden.

[How to connect Google with any NodeJS project](https://www.youtube.com/watch?v=X4mtsWfhNzw)

## Evalueren 

* Om de prestatie van onze website te kunnen verifiëren heb ik een extension gedownload in Visual studio code. De extension heet "Thunder Client". Met deze extension kan ik kijken naar wat de grootte is van het bestand en hoe snel de pagina wordt geladen. Op deze manier heb ik getest of de website een goede prestatie biedt op het internet van tegenwoordig.

* Om feedback te kunnen ontvangen op ons product hebben we ons product gepresenteerd in de les. Aan de hand van de presentatie kan er feedback verzameld worden. De feedback hebben we gekregen in de vorm van complimenten en vragen over hoe een bepaalde proces is gemaakt. Zo werd er gevraagd hoe ik Google heb kunnen koppelen aan de website. Dit heb ik vervolgens uitgelegd door te vertellen dat Google een open source aan API heeft. Hierop kunnen er bepaalde koppelingen gemaakt worden met Google-services. Zo heb ik de toepassing van authenticatie met Google geopend op Google Cloud en dit gekoppeld aan de website. Met de Google Cloud kunnen er nog veel meer API’s gebruikt worden als toepassing op de website. 

## Samen ontwerpen 👥

* Samen met Justin waren wij verantwoordelijk voor de backend van de website. De samenwerking tussen ons ging erg goed, omdat wij elkaar altijd om feedback konden vragen. Ook als er een vraag is waar iemand op vast loopt kon de andere toch nog even meekijken naar de code om er een verbetering in te verwerken.

Niet alleen backend heb ik om hulp gevraagd. Soms heb ik ook hulp gevraagd aan de James. Bij hem heb ik vele verschillende feedback kunnen verzamelen en toepassingen in mijn code kunnen verwerken die de website een boost geeft.

## Georganisseerd ontwerpen

* Om georganiseerd te ontwerpen is er door James een Github project opgesteld. In dit project kan er goed bekeken worden wie welke taak doet en welke taken er nog gedaan moet worden. Ook kan er gekeken worden naar de categorie van de werkzaamheden. Zo kan er in de backend gecodeerd worden, maar ook in de front end. Ook kan het onderwerp van de werkzaamheden bekeken worden, zo hebben we functionaliteit, technisch/n.v.t. en pagina. 

Ook hou ik alles bij in de wiki, zodat alles wat er tijdens het project is gebeurd in een goed documentatie wordt vastgelegd. In de wiki vertel ik bij elke competentie wat ik ervoor gedaan heb en hoe ik erin ben gegroeid. 

## Professioneel ontwerpen

* Aan de hand van de feedback sessies heb ik mijn werk kunnen laten zien en er feedback op kunnen verzamelen. Ik heb niet veel vragen gehad over codes. Hierdoor heb ik niet veel hulp nodig gehad van de docent. Wel heb ik een aantal kleine code vragen aan mijn teamgenoten gesteld en hier hulp bij ontvangen. De code vragen die ik hierdoor heb gehad, waren verholpen voordat ik de docent heb kunnen spreken. 

Ook heb ik feedback gekregen op de wiki. Hierop heb ik wel goede feedback ontvangen, waaronder het beter beschrijven van het onderzoeksproces. Dit heb ik vervolgens verbeterd.


* Om onze website professioneel aan te pakken hebben we als team de website gepresenteerd aan andere studenten. Met behulp van het presenteren kan er feedback verzameld worden en verwerkt worden in het project. Ook individueel feedback ophalen van medestudenten voor onze website is een goede professionele manier om de website te verbeteren. 

## Vakkundig ontwerpen

* De code in de backend en ook frontend is geschreven met als doel een goede performance van onze website. Dit is behaald door zo min mogelijk onnodige code te schrijven. Ook de keuze van het laten zien van images hebben we zo zuinig mogelijk gedaan door te kijken naar de file size. Door de file size zo laag mogelijk te maken kunnen we ervoor zorgen dat de gebruiker niet zo snel van onze website af gaat.

* Als team hebben we codingstandards opgesteld om een zo leesbaar en consistente code te schrijven. 