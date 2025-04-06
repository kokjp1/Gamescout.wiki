# Week 1 

## Competentie A. Orienteren en begrijpen 

In de eerste week van het project heb ik onderzoek gedaan naar hoe we het concept kunnen omzetten in de styling van onze pagina, zo hebben we onderzocht naar wat de problemen zijn van onze gebruikers en dit omzetten naar een concept. Door documentatie te lezen en gebruikers needs van gamers te bekijken ben ik achter bepaalde inzichten gekomen en heb ik dit samen met James vertaald in figma naar een ontwerp. Ik heb verschillende tuturials en opdrachten gemaakt onderander in List JS aangezien dit een nieuw element is waar ik nog nooit iets mee heb gedaan. En dit later in het project wil gaan toepassen om dit te leren.

## Competentie B. Verbeelden en conceptualiseren 

Samen met James hebben we op Figma schermen uitgewerkt die we kunnen gebruiken bij het coderen. Er zullen tijdens het ontwikkelen zeker nog dingen veranderen maar een sterke basis helpt erg met het coderen.

![](https://github.com/kokjp1/ProjectTech/blob/main/.wiki-images/bookmarks.png)

![](https://github.com/kokjp1/ProjectTech/commit/8641b66a56f720364bf66cac010da7cadcdfbd17)

Ook heb ik gekeken naar vergelijkbare websites en wat voor structuur zij hebben toegepast in de pagina's.

![](https://github.com/kokjp1/ProjectTech/commit/667af306ad5365e27fffa0e334e71d9fb9cee16f)



Competentie C.Prototypen 

Voor mij was het werken in een team aan een project op GitHub nieuw en heb ik als eerste leren werken met het mergen, pushen en pullen van aparte branches. Eerst was het noodzaak om hier comfortabel mee te worden voordat ik andere dingen begon te doen. James was al wat verder gegaan met de frontendstyling en had al een prototype in elkaar gezet, ik heb alle variabele verbonden aan de kleuren van de website. Het werken in EJS bestanden en aparte css bestanden was nieuw voor mij maar dit kreeg ik snel door.

## Styling

Ik heb code geschreven voor de styling van enkele pagina's, dit waren vooral dingen die ik al eerder heb gedaan in Frontend of bij internetstandaarden. Na even opfrissen kwam ik er weer redelijk in.

a {
  text-decoration: none;
}
ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 1.5em;
  align-items: center;
}

ul li {
  width: 50%;
}

li article {
  display: flex;
  gap: 1em;
  padding: 1.5em;
  background: var(--gradient-primary);
  backdrop-filter: var(--blur-amount);
  -webkit-backdrop-filter: var(--blur-amount);
  border-radius: var(--border-radius-xl);
  border: var(--border-width-xxthick) solid var(--color-gray-light);
  font-size: var(--font-size-sm);
  width: 100%;
  color: var(--color-text);
  align-items: center;
  animation: formFadeIn 1.5s forwards;
  transition: all 0.4s ease-out;
}

li article img {
  width: 120px;
  height: 120px;
  object-fit: cover;
  border-radius: var(--border-radius-lg);
}

li article div {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

li article h2 {
  margin: 0 0 0.5em 0;
  font-size: var(--font-size-md);
}

li article p {
  margin: 0.25em 0;
  font-size: var(--font-size-sm);
}

li article:hover {
  transform: scale(1.05);
  box-shadow: var(--shadow-lg);
  background: var(--gradient-primary-hover);
}

h1 {
  text-align: center;
  margin-top: 1em;
  margin-bottom: 1em;
}



Competentie D. Evalueren 


Competentie E. Samen ontwerpen

Mijn mede frontender had al meer ervaring met frontend dan ikzelf en daardoor heb ik hem vaak om hulp gevraagd en naast de tuturials heb ik dus veel aan James gehad. Verder heb ik gecommuniceerd met de backenders onderandere op de bookmark pagina waar de opslaan functie aanwezig is, dit was een comobinatie van frontend en backend. 





Same