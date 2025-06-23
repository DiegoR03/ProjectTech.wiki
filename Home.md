# 1. Algemene Informatie

## 1.1 Teamleden
* Diego Ramón Schluter
* Ocean Gonen
* Anna Tolhuis
* Xavannah Baars 

## 1.2 Rolverdeling
* Diego Ramón Schluter - Frontend en Backend Developer 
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

# 2. Oriënteren en begrijpen
## 2.1 Gebruikersbelangen

**Belangen onderzocht**

Ik heb in week 4 gewerkt aan het uitwerken van de gebruikers belangen in de vorm van functionaliteiten. Dit houdt in dat ik onderzoek heb gedaan naar wat gebruikers verwachten van onze website (Een website met ons concept was bijvoorbeeld https://verhuisdieren.nl/), wat zij verwachten van bepaalde functies en pagina's, maar ook hoe makkelijk onze website is om te gebruiken. Eerst heb ik een lijst gemaakt van alle functies die ik, destijds, kon verzinnen en in onze website moest verwerken. Dit zijn bijvoorbeeld:
* Login
* Registreren
* Wachtwoord aanpassen
* Account pagina (Info over gebruiker)
* Browsen (Laat de gebruiker dieren opzoeken en filteren)
* Dieren uploaden (Geef de gebruikers de mogelijkheid om zelf dieren te posten)
* Favorieten (Als gebruikers een dier hebben gevonden moeten ze deze op kunnen slaan)
* Een vorm van contact (Dit kan zij een in-web notificatie, of een email)

Deze belangen zijn niet alleen in week 1 vastgesteld, maar zijn bijgewerkt over de weken heen naarmate wij onze functies af hadden en ervoor wilden zorgen dat gebruikers de beste ervaring hebben. In week 4 hadden wij onze eerste werkende versie met onze API, maar vanuit daar zagen wij meerdere problemen:
* Indeling van pagina's waren rommelig (Te veel buttons die dezelfde functies hadden)
* Veel herhaling (Als de pagina herlaad moeten veel opties herhaald worden door de gebruiker)
* De 'Happy flow’ was niet duidelijk (Het was voor gebruiker vaak niet duidelijk waar zij naartoe konden gaan op een pagina)

**Belangen lijstje**

Aan het eind van alle tests heb ik een klein lijstje gemaakt waar wij ons aan gingen houden voor de rest van de periode:
* Elke pagina moet één functie hebben (Dus op de browse pagina moet je alleen dieren kunnen browsen, de op de account pagina heb je alleen functies die met jouw account te maken hebben, etc.)
* Op elke pagina moet je in één keer zien wat je kan doen (Door middel van duidelijke kleuren), waar je naar toe kan en het moet in één click accessibel zijn.
* Elke pagina moet dezelfde stijl hebben (Zo weet de gebruiker altijd wat zij kunnen doen en moeten zij niet wennen aan een nieuwe pagina)
* Laad tijd moet snel zijn (Gebruikers willen niet langer dan 2 á 3 seconden wachten)
* De User Interface moet netjes modern zijn, maar wel duidelijk (Laat zien wanneer een element een button is, text of interactief is)

# 2.2 Technische Analyse

**Doel**

Een website waarop gebruikers dieren kunnen zoeken die passen bij hun voorkeuren. De data komt uit een zelfgebouwde backend of een externe API. Gebruikers kunnen filteren op o.a. soort, leeftijd, karakter en locatie.

---

## API-koppeling – Opties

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

## Filterfunctionaliteit – Opties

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

## Matchlogica – Opties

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

# 3. Conceptualiseren & verbeelden
## 3.1 Conceptontwikkeling
### Brainstormen 
Voordat we konden beginnen aan het ontwerpen en coderen van een website moesten we natuurlijk eerst met een idee komen. Dus in week 3 zijn we begonnen met een Brainstorm sessie. We gaven onszelf de uitdaging om met zo veel mogelijk ideeën te komen die we konden verwerken in een Matching website. We zijn allemaal met verschillende ideeën gekomen, maar hier onder zie je de vier beste ideeën die we bedacht hadden. 

### Concept 
We hebben voor een interactieve pet-matching website waarop gebruikers huisdieren kunnen vinden of aanbieden op basis van persoonlijke voorkeuren. Door middel van een matching-algoritme worden gebruikers gekoppeld aan geschikte huisdieren, gebaseerd op factoren zoals levensstijl, leeftijd, gezinssituatie, enz. Dit maakt het adoptieproces persoonlijker, efficiënter en gebruiksvriendelijker dan traditionele adoptiesites. Het platform gaat verder dan alleen matching. Gebruikers kunnen ook met elkaar in contact komen om ervaringen te delen of vragen te stellen over het dier.

### Job Stories 
**Ocean**

* **De Familiegebruiker** | Wanneer ik een huisdier wil adopteren en mijn gezin moet betrekken bij de beslissing, wil ik een functie in de app die het mogelijk maakt om dierenprofielen te delen met mijn gezinsleden, zodat we samen kunnen bespreken welk huisdier we willen adopteren en er een gezamenlijke beslissing genomen kan worden.

* **De Verantwoordelijke Dierenliefhebber** | Wanneer ik geïnteresseerd ben in het adopteren van een huisdier, wil ik gedetailleerde informatie kunnen vinden over de gezondheid, het gedrag en de vereisten van het dier, zodat ik er zeker van ben dat ik het dier de juiste zorg kan bieden en het een goed thuis kan geven.

* **De Ervaren Dierenbezitter** | Wanneer ik een tweede of derde huisdier wil adopteren, wil ik kunnen filteren op dieren die specifieke gedragskenmerken of behoeften hebben die passen bij mijn ervaring met huisdieren, zodat ik zeker weet dat het nieuwe huisdier goed in mijn bestaande situatie past en ik het juiste niveau van zorg kan bieden.

**Xavannah**

* **Het juiste huisdier voor jou kiezen** | Als ik niet zeker weet welk huisdier bij me past, wil ik beschikbare dieren filteren op ras, leeftijd en gedrag, zodat ik het geschikte dier kan selecteren.

* **Een huisdierenprofiel bekijken** | Als ik een huisdier tegenkom dat me interesseert, wil ik foto's, video's en een profiel bekijken, zodat ik het gedrag en uiterlijk kan begrijpen voordat ik een afspraak maak.

* **Huisdieren opslaan** | Als ik op zoek ben naar een huisdier, maar nog niet klaar ben om me te binden, wil ik huisdieren opslaan in een lijst met favorieten, zodat ik ze later gemakkelijk kan vinden en vergelijken.

**Diego**

* **Keuzes** | Wanneer ik een huisdier wil adopteren en ik moet een beslissing nemen, wil ik in de app een functie die het mogelijk en makkelijk maakt om een dier uit te kiezen; alleen of met iemand anders, zodat ik er zeker van kan zijn dat ik later geen spijt krijg of niet de vaardigheden heb om voor het dier te zorgen

* **Informatie** | Wanneer ik een huisdier wil adopteren, wil ik informatie over het huisdier kunnen vinden, zodat ik zeker weet dat ik goed voor het dier kan zorgen en zodt ik goed ben voorbereid op het dier.

* **Meerdere dieren** | Wanneer ik nog een huisdier wil adopteren, wil ik in de app een functie zodat ik kan zien welke dieren 'compatible' zijn met mijn huidige huisdier, zodat ik zeker weet dat mijn huisdieren met elkaar om kunnen gaan en niet ruzie krijgen

**Anna**

* **De oudere gebruiker** | Zoekt een rustig, ouder huisdier en wil dit eenvoudig kunnen vinden via duidelijke filters en een overzichtelijke, eenvoudige interface. Belangerijk is dat de gebruiker dit makkelijk kan vinden en het ook goed en duidelijk leesbaar is.

* **De dierenvriend** | Wil meerdere favoriete dieren kunnen opslaan en meldingen ontvangen over beschikbaarheid. Zo blijft hij op de hoogte en kan hij snel reageren als er een match vrijkomt.

* **Het gezin** | Zoekt een gezinsvriendelijk huisdier dat kindvriendelijk, speels maar ook goed te begeleiden is. Filters op energieniveau, leeftijd en gedrag helpen hen de juiste keuze te maken.

* **De fokker of verzorger** | Wil eenvoudig dieren kunnen aanbieden met foto's en kenmerken via een uploadformulier. Zo kunnen ze snel en overzichtelijk een dier presenteren aan geïnteresseerde gebruikers. 

## 3.2 Functionaliteiten

### Registreren
De gebruiker moet een account kunnen aanmaken. Via MongoDB moeten wij dit account omzzetten in informatie zodat de gebruiker deze altijd kan gebruiken om opnieuw in te loggen

**Benodigdheden:**

* Username aanmaken
* E-mail invullen
* Wachtwoord aanmaken
* Wachtwoord herhalen
* Al een account? Log in
Het moet een simpele pagina zijn met niet veel verschillende elementen zodat gebruikers meteen weten wat ze hier kunnen doen en hoeveel ze moeten doen om een account aan te maken. 

### Inloggen
De gebruiker moet kunnen inloggen op hun gemaakte account. Via MongoDB kunnen wij informatie door de gebruiker aan laten maken en in de vorm van een account omzetten zodat zij kunnen inloggen.

**Benodigdheden:**

* Username/E-mail invullen
* Wachtwoord invullen
* Nog geen account? Registreer nu
* Wachtwoord vergeten?

Het moet een simpele pagina zijn met niet veel verschillende elementen zodat gebruikers meteen weten dat ze hier moeten inloggen.

### Zoekprofiel

Naast het creëren van een normale gebruikers profiel, kun je tijdens het zoeken voor een dier ook een Zoekprofiel maken. Hier kun je aangeven welk dier je wilt zonder dat je je hele eigen account moet aanpassen op jouw keuzes. Dit account kun je maken op de zoekpagina. Dus je hebt straks een Gebruikersprofiel EN een Zoekprofiel

### Filteren (+ wis filters)

Tijdens het zoeken van dieren moeten mensen kunnen filteren, zodat hun resultaten meer zijn gebaseerd op wat ze nodig hebben/willen. Mensen willen vaak specifieke dieren in specifieke omstandigheden, dus willen we mensen de optie geven om meerdere keuzes te maken.

**Filter keuzes**

* Soort dier
* Leeftijd
* Activiteit (Hoe druk een dier is)
* Afstand
* Naam (Optioneel)
* Afkomst (Gezin of Asiel)

### Zoeken

Gebruikers moeten bepaalde dieren of zelfs personen opzoeken, zodat ze specifieke zoekresultaten kunnen krijgen in plaats van een uitgebreid resultaat. Dit geeft de gebruikers een betere ervaring en zorgt voor meer orde op de website zelf.

**Zoek resultaten**

* Dieren
* Accounts
* Locatie

### Connecten

Om het contact simpeler te houden tussen de gebruiker en verkopen, kun je connecten met een verkoper. Zo houd je gemakkelijk contact en hoef je niet steeds opnieuw te zoeken naar het account/dier.

### Favorieten

Tijdens het zoeken zullen gebruikers ongetwijfeld meerdere dieren vinden die ze leuk genoeg vinden om te adopteren, dus we willen de gebruikers 'Favorieten' laten kiezen. Elk dier dat zij als favoriet kiezen wordt in een lijst geplaatst zodat ze deze later kunnen terugkijken en vergelijken.

### Kan worden gebruikt zonder account, maar moet inloggen voor liken en contact

De gebruikers hebben niet altijd zin om een heel account aan te maken, terwijl ze maar even rond willen kijken naar dieren of zelfs alleen één dier willen bekijken. Dus wij willen de gebruikers de mogelijkheid geven om de website te gebruiken, maar zonder in te loggen. Het verschil is dat je dan minimum functies krijgt en geen contact op kan nemen met de verkoper van het dier. Zo heb je minder kans op oplichters en houden we alles netjes en duidelijk voor de verkopers.

## 3.2 Visueel communiceren

## 3.3 Stijlgids
Tijdens het proces van ons concept visueel tot leven brengen zijn we lang bezig geweest met het vinden van onze eigen stijl en merk identiteit.

### Naam en merkidentiteit
Naam: PetMatch

Slogan: “Find your purr-fect match with PetMatch!”

Visie: “Discover your ideal pet companion through our tailored matching algorithm that considers your lifestyle and preferences.”

Misie: “At PetMatch, we simplify pet adoption by connecting you with your ideal furry friend through a smart, personalized platform. Together, we create joyful, lasting relationships while giving shelter animals the loving homes they deserve.”

### Logo

We hebben het logo ontworpen als strak en duidelijk merk imago. Het oranje poot afdrukje zorgt voor een beeldmerk en de PetMatch in de zelfde kleur blauw als we op de website gebruiken voor een strakke en professionele uitstraling.

<img width="464" alt="Screenshot 2025-06-23 at 18 11 14" src="https://github.com/user-attachments/assets/0da2e0c8-4d20-4f5d-a602-d688df2e6f9a" />

### Kleuren en vormgeving
**Kleuren:**
* Primaire kleur: Blauw - #4177BE
* Accent kleur: Oranje - #F47429
* Font kleur: Donkerblauw - #0D3149
* Achtergrond kleur: Wit - #FFFFFF

<img width="884" alt="Screenshot 2025-06-23 at 17 51 19" src="https://github.com/user-attachments/assets/c95a2b0b-f384-4bb0-b266-ac57db29a1e2" />

Omdat we onze website zo toegankelijk mogelijk willen maken hebben we er voor gekozen om hem ook voor darkmode te ontwerpen. We hebben kleuren gekozen die passen bij ons concept maar toch wel leesbaar toegankelijk zijn voor de gebruiker. 

**Kleuren darkmode:**
* Primaire kleur: Blauw - #033B85
* Accent kleur: Oranje - #E7621AE7621A
* Font kleur: Wit - #FFFFFF
* Achtergrond kleur: #000000
<img width="633" alt="Screenshot 2025-06-23 at 18 05 14" src="https://github.com/user-attachments/assets/f00c22e5-4e72-47d3-a554-b6255bced721" />

### Typografie 
We hebben gekozen voor het font Montserrat. De uitstraling van dit font is duidelijk en strak waardoor het aansluit op onze uitstraling. Het is een font leesbaar is op zowel desktop als mobiel en is compatibel met de meeste platforms en browsers. 

<img width="448" alt="Screenshot 2025-06-23 at 17 53 43" src="https://github.com/user-attachments/assets/5f24ebaa-cb74-4245-87bf-1cc1001b472a" />

### Vormen & stijl
Voor ons concept wouden we graag een gebruiksvriendelijke website maken die wel aansluit op de doelgroep. De ronde vormen voor een zachtere uitstraling. Daarnaast is de layout simpel en strak om de dieren naar voren te laten komen. We maken gebruik maken van icons en dierlijke elementen om wat aantrekkelijker te maken voor de gebruiker. Daarnaast houden we rekening met een simpel en strak vlakken bij product cards en images om maar met een border radius zodat de harde hoeken eraf zijn. Hierdoor sluit het aan op onze volwassene doelgroep maar wordt de website niet te strak.

////// voorbeelden plaatsen ////////

# 4. Prototypen
## 4.1 Prototypeontwikkeling

We zijn begonnen met een lijst maken van alle paginas die er ontworpen moesten worden. 

* Homepage
* Browse (Filters)
* Detail
* Accouunt (Huisdieren aanbieden, Husdieren settings, Profiel wijzigen)
* Favorites (Favoriete dieren laten zien)
* Login
* Register account
* Pet search profile
* Forgot password


## 4.2 Documentatie per pagina 
### Homepage

### Browse 

### Detail
Voor deze pagina waren dingen, zoals **Visuele hyrarchie**, **structuur** en **toegankelijkheid** erg belangrijk. Het moet goed leesbaar en door te scannen zijn voor een gebruiker. Hiervoor hebben we een duidelijke structuur neergezet waarin:
* Filter labels duidelijk terug komen op de pagina.
* Meerder foto's in een slider weergegeven worden (Op meerdere manieren toegankelijk).
* Omschrijving van het dier duidelijk weergegeven.
* Extra informatie wordt onder de omschrijving weergegeven.
* Like functie die de pagina niet laat herladen en duidelijk aangeeft als het dier is geliked. 

### Account 

### Search profile 

### Login


# 5. Evalueren
## 5.1 Productfeedback

### Feedbacksessie 1 – Visuele consistentie en leesbaarheid
**De feedback:**
We kregen als feedback dat ons kleurgebruik te druk en soms slecht leesbaar was. Dit leidde tot verwarring en verminderde toegankelijkheid.

**De aanpak na de feedback:**
Nieuw kleurenpalet gekozen met donkere basiskleuren en één accentkleur, waardoor elementen beter zichtbaar zijn.
We hebben consistente elementen zoals de header en buttons op alle pagina’s gelijk getrokken in stijl en positie. Dit verhoogt de herkenbaarheid en zorgt voor een rustigere, overzichtelijke interface.

### Feedbacksessie 2 – Prioriteiten stellen
**De feedback:**
In de tweede sessie werd benadrukt dat we ons beter moesten focussen op de belangrijkste onderdelen van het product vóórdat we extra functionaliteiten gingen toevoegen.

**De aanpak na de feedback:**
We zijn onderling gaan plannen en afstemmen wie wat doet, en hebben we minder belangrijke uitbreidingen tijdelijk geparkeerd.
Deze keuze zorgde voor meer overzicht, betere taakverdeling en een stabielere basisfunctionaliteit.

### Feedbacksessie 3 – Gebruiksvriendelijkheid van account- en zoekpagina
**De feedback:**
In een klassikale feedbackronde kregen we te horen dat de buttons op de accountpagina te onopvallend waren, wat de navigatie lastig maakte.
Ook kregen we feedback op het zoekprofiel, dat te lang en onoverzichtelijk was.

**De aanpak na de feedback:**
We hebben dit meteen opgelost door de styling van buttons aan te passen, zodat ze visueel beter opvallen en gebruikers sneller begrijpen waar ze op moeten klikken.
Het zoekprofiel en aantal vragen is teruggebracht naar 10 vragen. Dit maakt het invullen intuïtiever en verhoogt de gebruikerstevredenheid.

### Feedbacksessie 4 – Toegankelijkheid
**De feedback:**
In de vierder sessie werd er naar de detailpagina gericht naar een toegankelijk design met namen op de foto slider.  

**De aanpak na de feedback:**
Een optie toegevoed om door de slider heen te scrollen met een muis of trackpad.
Een optie toegevoegd om met de arrowkeys < > naar rechts en links te gaan door de slider heen.

# 6. Vakkundig ontwerpen
## 6.1 Standaarden

### Coding Standards
Voordat wij begonnen met het coderen, hebben wij als team een paar coding standards gezet zodat later in het project elkaars code makkelijk konden begrijpen, en zodat er minder verwarring zou ontstaan. Het volgende lijstje is wat wij hebben afgesproken:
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

### Performance
CSS code is minified met npm cssnano. Dit scheelt witregels.
Foto's zijn altijd onder de 500kb, dit zorgt ervoor dat de website snel blijft en niet lang laadt.
Mappen zijn structureler met een betere indeling, ik heb overbodige mappen samen gevoegd (js and scripts)

### Clarity and Simplicity
We hebben tijdens het ontwerpen van onze website rekening gehouden met het makkelijk begrijpbaar maken van bepaalde acties die uitgevoerd kunnen worden. Door duidelijke knoppen toe te voegen en een simpele lay-out willen we het gebruikers zo makkelijk mogelijk maken om een dier te adopteren. 

We hebben door verschillende manieren rekening gehouden met simplicity. We hebben bijvoorbeeld op de browse pagina huisdieren staan met daarbij alleen de belangrijkste informatie over het huisdier. Alle overige informatie die handig is om te weten als je een huisdier adopteert staat op de detailpagina van het huisdier. 

### Visuele Hiërarchie en Consistentie
Tijdens het ontwerpen heb ik rekening gehouden met de visuele hiërarchie en consistentie van het ontwerp. De belangrijke informatie krijgt een groter en vetgedrukt lettertype. Elementen die belangrijk zijn krijgen een opvallende kleur om aandacht te trekken. Door steeds terug kerende elementen te gebruiken en dezelfde stijl aan te houden creëer je consistentie. Hierdoor heb je weet de gebruiker wat hij kan verwachten en heb je merkidentiteit. 

### Accessibility
We hebben de kleuren getest op de WCAG-contrastnormen zodat ze niet alleen goed leesbaar zijn maar ook toegankelijk. Het contrast zorgt ervoor dat je een grote doelgroep van mensen met minder goed visueel contrast ook de interface zonder moeite kunnen begrijpen. 

### Feedback and Responsiveness
We hebben op de website verschillende manieren van feedback verwerkt om de gebruikers in de goede richting te sturen en te helpen met problemen oplossen. Hieronder staan twee voorbeelden van feedback die we hebben toegepast op onze website. 
