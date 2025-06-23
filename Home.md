Welcome to the ProjectTech wiki!
# 1. Algemene Informatie

## 1.1 Teamleden
* Diego Ramón Schluter
* Ocean Gonen
* Anna Tolhuis
* Xavannah Baars 

## 1.2 Rolverdeling
* Diego Ramón Schluter - Backend Developer 
* Ocean Gonen - Backend Developer 
* Anna Tolhuis - Frontend en Backend Developer 
* Xavannah Baars - Frontend Developer 

## 1.3 Coding Standards
* Camel Case
* Engels
* Single quote
* Punt komma's gebruiken
* Comments toevoegen
* boolean gebruik werkwoord (voorbeeld = isEating)
* function gebruik ook werkwoord (voorbeeld = loadHome)
* Gitflow, geef duidelijke updates wat je pushed
* Standaard samantisch HTML/CSS
* File names, wees consistent en gebruik underscores, root namen van kleuren

## 1.4 Figma Link
https://www.figma.com/design/jmdUsETSxNEe4IkVXrW1Cl/ProjectTech---Team2?node-id=0-1&t=I3cECRXZtMKmqXXe-1

# 2. Concept
## 2.1 Musts
### Must
* Environment
* Age
* Sex
* Type
* Price
* Size
* Time consumption

### Extra
* Status

## 2.2 Job stories:
**Ocean**
- De Familiegebruiker
Wanneer ik een huisdier wil adopteren en mijn gezin moet betrekken bij de beslissing, wil ik een functie in de app die het mogelijk maakt om dierenprofielen te delen met mijn gezinsleden, zodat we samen kunnen bespreken welk huisdier we willen adopteren en er een gezamenlijke beslissing genomen kan worden.

- De Verantwoordelijke Dierenliefhebber
Wanneer ik geïnteresseerd ben in het adopteren van een huisdier, wil ik gedetailleerde informatie kunnen vinden over de gezondheid, het gedrag en de vereisten van het dier, zodat ik er zeker van ben dat ik het dier de juiste zorg kan bieden en het een goed thuis kan geven.

- De Ervaren Dierenbezitter
Wanneer ik een tweede of derde huisdier wil adopteren, wil ik kunnen filteren op dieren die specifieke gedragskenmerken of behoeften hebben die passen bij mijn ervaring met huisdieren, zodat ik zeker weet dat het nieuwe huisdier goed in mijn bestaande situatie past en ik het juiste niveau van zorg kan bieden.

**Xavannah**
- Choosing the right pet for you
When I’m unsure which pet is the right match for me, I want to filter available animals by breed, age, and behaviour?, so I can select which animal is suitable for me. 

- Viewing a pets profile 
When I come across a pet that interests me, I want to view photos, videos, and a profile, so I can understand its behaviour/ rate its appearance before arranging a visit.

- Saving pets 
When I’m looking for a pet but not ready to commit yet, I want to save pets to a “Favorites” list, so I can find them easily and compare them later.

**Diego**

**Anna**
- De oudere gebruiker
Zoekt een rustig, ouder huisdier en wil dit eenvoudig kunnen vinden via duidelijke filters en een overzichtelijke, eenvoudige interface. Belangerijk is dat de gebruiker dit makkelijk kan vinden en het ook goed en duidelijk leesbaar is.

- De dierenvriend
Wil meerdere favoriete dieren kunnen opslaan en meldingen ontvangen over beschikbaarheid. Zo blijft hij op de hoogte en kan hij snel reageren als er een match vrijkomt.

- Het gezin
Zoekt een gezinsvriendelijk huisdier dat kindvriendelijk, speels maar ook goed te begeleiden is. Filters op energieniveau, leeftijd en gedrag helpen hen de juiste keuze te maken.

- De fokker of verzorger
Wil eenvoudig dieren kunnen aanbieden met foto's en kenmerken via een uploadformulier. Zo kunnen ze snel en overzichtelijk een dier presenteren aan geïnteresseerde gebruikers.


## 2.3 Het idee 
Ons project is een interactieve pet-matching website waarop gebruikers huisdieren kunnen vinden of aanbieden op basis van persoonlijke voorkeuren. Door middel van een matching-algoritme worden gebruikers gekoppeld aan geschikte huisdieren, gebaseerd op factoren zoals levensstijl, leeftijd, gezinssituatie, enz. Dit maakt het adoptieproces persoonlijker, efficiënter en gebruiksvriendelijker dan traditionele adoptiesites. Het platform gaat verder dan alleen matching. Gebruikers kunnen ook met elkaar in contact komen om ervaringen te delen of vragen te stellen over het dier.

## 2.4 Layout/ navigation for the site 
* Homepage
* Browse 
* Detail
* Account
* Favorites
* Login
* Register account
* Pet search profile 
* Forgot password 

# 3. Functionaliteiten

## 3.1 Registreren
De gebruiker moet een account kunnen aanmaken. Via MongoDB moeten wij dit account omzzetten in informatie zodat de gebruiker deze altijd kan gebruiken om opnieuw in te loggen

**Benodigdheden:**

* Username aanmaken
* E-mail invullen
* Wachtwoord aanmaken
* Wachtwoord herhalen
* Al een account? Log in
Het moet een simpele pagina zijn met niet veel verschillende elementen zodat gebruikers meteen weten wat ze hier kunnen doen en hoeveel ze moeten doen om een account aan te maken. 

## 3.2 Inloggen
De gebruiker moet kunnen inloggen op hun gemaakte account. Via MongoDB kunnen wij informatie door de gebruiker aan laten maken en in de vorm van een account omzetten zodat zij kunnen inloggen.

**Benodigdheden:**

* Username/E-mail invullen
* Wachtwoord invullen
* Nog geen account? Registreer nu
* Wachtwoord vergeten?

Het moet een simpele pagina zijn met niet veel verschillende elementen zodat gebruikers meteen weten dat ze hier moeten inloggen.

## 3.3 Zoekprofiel

Naast het creëren van een normale gebruikers profiel, kun je tijdens het zoeken voor een dier ook een Zoekprofiel maken. Hier kun je aangeven welk dier je wilt zonder dat je je hele eigen account moet aanpassen op jouw keuzes. Dit account kun je maken op de zoekpagina. Dus je hebt straks een Gebruikersprofiel EN een Zoekprofiel

## 3.4 Filteren (+ wis filters)

Tijdens het zoeken van dieren moeten mensen kunnen filteren, zodat hun resultaten meer zijn gebaseerd op wat ze nodig hebben/willen. Mensen willen vaak specifieke dieren in specifieke omstandigheden, dus willen we mensen de optie geven om meerdere keuzes te maken.

**Filter keuzes**

* Soort dier
* Leeftijd
* Activiteit (Hoe druk een dier is)
* Afstand
* Naam (Optioneel)
* Afkomst (Gezin of Asiel)

## 3.5 Zoeken

Gebruikers moeten bepaalde dieren of zelfs personen opzoeken, zodat ze specifieke zoekresultaten kunnen krijgen in plaats van een uitgebreid resultaat. Dit geeft de gebruikers een betere ervaring en zorgt voor meer orde op de website zelf.

**Zoek resultaten**

* Dieren
* Accounts
* Locatie

## 3.6 Connecten

Om het contact simpeler te houden tussen de gebruiker en verkopen, kun je connecten met een verkoper. Zo houd je gemakkelijk contact en hoef je niet steeds opnieuw te zoeken naar het account/dier.

## 3.7 Favorieten

Tijdens het zoeken zullen gebruikers ongetwijfeld meerdere dieren vinden die ze leuk genoeg vinden om te adopteren, dus we willen de gebruikers 'Favorieten' laten kiezen. Elk dier dat zij als favoriet kiezen wordt in een lijst geplaatst zodat ze deze later kunnen terugkijken en vergelijken.

## 3.8 Kan worden gebruikt zonder account, maar moet inloggen voor liken en contact

De gebruikers hebben niet altijd zin om een heel account aan te maken, terwijl ze maar even rond willen kijken naar dieren of zelfs alleen één dier willen bekijken. Dus wij willen de gebruikers de mogelijkheid geven om de website te gebruiken, maar zonder in te loggen. Het verschil is dat je dan minimum functies krijgt en geen contact op kan nemen met de verkoper van het dier. Zo heb je minder kans op oplichters en houden we alles netjes en duidelijk voor de verkopers.

# 4. Technische Analyse

**Doel**

Een website waarop gebruikers dieren kunnen zoeken die passen bij hun voorkeuren. De data komt uit een zelfgebouwde backend of een externe API. Gebruikers kunnen filteren op o.a. soort, leeftijd, karakter en locatie.

---

## 4.1 API-koppeling – Opties

### Optie A: Zelf backend bouwen
- Gebruik **Node.js** met **Express.js**.
- Zet een database op met **MongoDB** 


### Optie B: Externe dieren-API integreren
- Gebruik een bestaande API, zoals:
  - [Petfinder API](https://www.petfinder.com/developers/)
  - [RescueGroups API](https://userguide.rescuegroups.org/)
- Zet een backend-proxy op voor extra filtering en controle.
- Eventueel opslaan in eigen database voor caching of uitbreidingen.

### Optie C: Mock-data gebruiken
- Genereer statische JSON met [Mockaroo](https://mockaroo.com/) of handmatig.
- Handig voor prototyping of als geen API beschikbaar is.
- Combineer eventueel met frontend filtering.

---

## 4.2 Filterfunctionaliteit – Opties

### Optie A: Backend filtering 
- Ontvang filters als query parameters in de backend.


### Optie B: Frontend filtering
- Haal alle dieren op via één request: `GET /dieren`.
- Voer filtering uit met JavaScript of React (`.filter()` functie).

Nadelen:

Alle data moet eerst geladen worden.
Minder schaalbaar bij grote datasets.

Voordelen:

Snelle implementatie.
Geen backend-logica nodig.

## 4.3 Matchlogica – Opties

Het doel van matchlogica is om dieren te rangschikken of selecteren op basis van hoe goed ze aansluiten bij de voorkeuren van de gebruiker.

---

### Optie A: Scoring-systeem 

- Elk dier krijgt een score gebaseerd op hoeveel kenmerken overeenkomen met de voorkeuren van de gebruiker.
- Resultaten worden gesorteerd van hoogste naar laagste score.
- Hiermee kun je ook suggesties tonen als er geen perfecte match is.


### Optie B: Hard filters (exacte match)

- Alleen dieren tonen die exact voldoen aan alle ingestelde voorkeuren van de gebruiker.
- Simpel te implementeren, maar minder flexibel.
- Kans op geen resultaten als gebruikers te specifieke voorkeuren instellen.
- Geschikt voor situaties waar alleen een perfecte match relevant is.

| Kenmerk                | Scoring-systeem | Hard filters |
|------------------------|------------------|--------------|
| Implementatie          | Gemiddeld        | Eenvoudig    |
| Flexibiliteit          | Hoog             | Laag         |
| Aanbevelingen mogelijk| Ja               | Nee          |
| Gebruikerservaring     | Flexibel | Strikt       |







