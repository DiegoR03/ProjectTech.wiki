# Hier komt het werk van Diego Ramon

## Week 3:

### Ideeën
#### Cake website
- Deel cake recepten met andere mensen
- Zoek andere recepten op
- Filter op smaak, kleur, aantal personen, tijd

#### Reis website
- Deel reizen met andere mensen
- Deel activiteiten
- Zoek reizen op
- Zoek reis groepen op
- Filter op afstand, budget, aantal personen, periode, activiteiten

#### Alle Recepten website
- Deel recepten met andere mensen
- Zoek andere recepten op
- Filter op smaak, aantal personen, tijd, ontbijt/lunch/diner

#### Muziek website
- Deel nummers met andere mensen
- Zoek muziek nummers op
- Filter op tijd, streams, onderwerp, upload tijd
- Maak met andere mensen een playlist

#### Fashion website
- Deel outfits of losse kleding stukken met elkaar
- Zoek verschillende onderwerpen of soorten kleding
- Zoek een specifiek profiel
- Filter op outfits, onderwerp, profiel, likes, tijd



## Job stories

### Keuzes 
Wanneer ik een huisdier wil adopteren en ik moet een beslissing nemen, wil ik in de app een functie die het mogelijk en makkelijk maakt om een dier uit te kiezen; alleen of met iemand anders, zodat ik er zeker van kan zijn dat ik later geen spijt krijg of niet de vaardigheden heb om voor het dier te zorgen

### Informatie
Wanneer ik een huisdier wil adopteren, wil ik informatie over het huisdier kunnen vinden, zodat ik zeker weet dat ik goed voor het dier kan zorgen en zodt ik goed ben voorbereid op het dier.

### Meerdere dieren
Wanneer ik nog een huisdier wil adopteren, wil ik in de app een functie zodat ik kan zien welke dieren 'compatible' zijn met mijn huidige huisdier, zodat ik zeker weet dat mijn huisdieren met elkaar om kunnen gaan en niet ruzie krijgen

## Week 4:
### Wireframes

#### Register Pagina - Desktop
<p float="left">
  <img src=https://github.com/user-attachments/assets/e8a1b3b0-fd3a-4279-9596-b30c6209e3a7 width= 490 height = auto/>
</p>

#### Register Pagina - Mobile
<p float="left">
  <img src=https://github.com/user-attachments/assets/997fd7e9-8e95-490c-962b-2f48e4994194 width= 200 height = auto/>
</p>

#### Login Pagina - Desktop
<p float="left">
  <img src=https://github.com/user-attachments/assets/61515765-78b8-467e-9d6e-6d1420b346cb width= 490 height = auto/>
</p>

#### Login Pagina - Mobile
<p float="left">
  <img src=https://github.com/user-attachments/assets/069333c1-4d6f-4d9b-8a0b-14ecd2092fa6 width = 200 height = auto/>
</p>

#### Merk identiteit

Naam: PetMatch
* Slogan: “Find your purr-fect match with PetMatch!”
* Visie: “Discover your ideal pet companion through our tailored matching algorithm that considers your lifestyle and preferences.”
* Missie: “At PetMatch, we simplify pet adoption by connecting you with your ideal furry friend through a smart, personalized platform. Together, we create joyful, lasting relationships while giving shelter animals the loving homes they deserve.”

#### Belangen lijstje
Eerst heb ik een lijst gemaakt van alle functies die ik, destijds, kon verzinnen en in onze website moest verwerken. Dit zijn bijvoorbeeld:
* Login
* Registreren
* Wachtwoord aanpassen
* Account pagina (Info over gebruiker)
* Browsen (Laat de gebruiker dieren opzoeken en filteren)
* Dieren uploaden (Geef de gebruikers de mogelijkheid om zelf dieren te posten)
* Favorieten (Als gebruikers een dier hebben gevonden moeten ze deze op kunnen slaan)
* Een vorm van contact (Dit kan zij een in-web notificatie, of een email)
* Een gebruikersvriendelijke UI (De gebruiker moet meteen weten wat hij/zij kan verwachten van de website)

Nadat ik een beeld had over hoe onze website in elkaar zou zitten had ik een klein lijstje gemaakt waar wij ons aan gingen houden voor de rest van de periode:
* Elke pagina moet één functie hebben (Dus op de browse pagina moet je alleen dieren kunnen browsen, de op de account pagina heb je alleen functies die met jouw account te maken hebben, etc.)
* Op elke pagina moet je in één keer zien wat je kan doen (Door middel van duidelijke kleuren), waar je naar toe kan en het moet in één click accessibel zijn.
* Elke pagina moet dezelfde stijl hebben (Zo weet de gebruiker altijd wat zij kunnen doen en moeten zij niet wennen aan een nieuwe pagina)
* Laad tijd moet snel zijn (Gebruikers willen niet langer dan 2 á 3 seconden wachten)
* De User Interface moet netjes modern zijn, maar wel duidelijk (Laat zien wanneer een element een button is, text of interactief is)
* De stijl moet consistent zijn

### Login/Register Page
De eerste pagina die ik ging uitwerken was de Login pagina. Hier kunnen gebruikers inloggen met hun email-adres en hun eigen gekozen wachtwoord. Zoals hierboven te zien is ben ik begonnen met het uitwerken van wireframes (Zie de wireframes van eerder op deze pagina) voor deze pagina. Daarna ben ik begonnen met het uitwerken van de eerste EJS code waar een ‘POST’ form in zit verwerkt. Deze form checkt of de informatie die is ingevoerd overeenkomt met de data van de bestaande gebruiker; daarna wordt de gebruiker ingelogd.

<p float="left">
    <img src=https://github.com/user-attachments/assets/93985ecf-b27c-4e33-89b3-3608e7aa4b72 width= 490 height = auto/>
    <img src=https://github.com/user-attachments/assets/c9c2526d-3fc6-4359-ad8e-4a9b1bc182c3 width= 490 height = auto/>
</p>

Ook heb ik een tweede gedeelte toegevoegd om te registreren. Hier kan de gebruiker een account aanmaken met zelf ingevulde informatie. Deze informatie wordt opgeslagen in een MongoDB collectie genaamd 'Users' doormiddel van een '/POST' en 'action=/register' functie zodat de gebruiker deze informatie weer aan kan roepen bij het inloggen.

<p float="left">
  <img src=https://github.com/user-attachments/assets/a6419c57-99b9-425d-bcec-2b860573751d width= 490 height = auto/>
<img src=https://github.com/user-attachments/assets/191b664a-da0d-4d2d-82b3-5c3d1cd0508d width= 490 height = auto/>

</p>

### Wachtwoord veranderen
Nadat ik klaar was met de login pagina kwam ik er al snel achter dat mensen hun wachtwoord niet konden veranderen zonder een heel nieuw account aan te maken. Dus heb ik de styling van de login pagina gebruikt om een pagina te maken om het wachtwoord aan te passen. Als je jouw: 
* Emailadres
* Nieuw wachtwoord
* Herhaling nieuw wachtwoord
invult, dan wordt jouw wachtwoord geupdate in de MongoDB collection met een FindOne functie. Die zoekt jouw email adres op en veranderd het wachtwoord van jouw account.

<p float="left">
  <img src=https://github.com/user-attachments/assets/78fe32fd-c4e0-4caf-8d7e-74653cbbdd0e width= 490 height = auto/>
<img src=https://github.com/user-attachments/assets/a7f3b577-366b-4c56-9fc8-8a5dd404f4e9 width= 490 height = auto/>

</p>

## Week 5

### Account pagina
Eenmaal ingelogd moest een gebruiker wel een overzichtelijk maar nette pagina hebben om al hun informatie te zien. Dus heb ik de account pagina verdeeld in vijf verschillende delen:
* My Info
* Recently Viewed
* Favorites
* Post-A-Pet
* Search Profiles

#### My Info
Als eerste ben ik begonnen met het uitwerken van de belangrijkste pagina, de My Info pagina. Op deze pagina krijg je beide informatie te zien over jou en jouw account, maar ook de dieren die jij hebt gepost op deze website. De pagina is verdeeld in een grid van `50% - 50%`, zo verdeeld ik de pagina in tweeën zodat ik het profiel gedeelte links kan houden, en de dieren aan de rechter kant. Ook ik deze hele pagina een `template`, dus als iemand anders inlogt ziet de indeling er hetzelfde uit, maar is de informatie anders.

<p float="left">
  <img src=https://github.com/user-attachments/assets/3440f89b-d85d-43d4-834e-8e43d28b0962 width= 490 height = auto/>
</p>

#### Recently Viewed
Eenmaal klaar met de MyInfo pagina, wilde wij terug zien welke dieren wij, als gebruiker, hadden bekeken op de website. Zo voorkom je dat iemand een dier heeft gevonden, maar het later niet meer terug kan vinden. Hiervoor heb ik een aparte tab gemaakt waar alle `recente dieren` zich vinden. Om het overzichtelijk te houden, heb ik ervoor gekozen om `maximaal vijf recente dieren` te laten zien. Dit is mogelijk vanwege de `Slice()` functie.

<p float="left">
  <img src=https://github.com/user-attachments/assets/7a8871ee-7887-46e0-827b-b96bb2316642 width= 490 height = auto/>
</p>

Ook worden deze recente dieren verwijderd na `120 uur (vijf dagen)` zodat het niet te rommelig wordt, en zodat je niet dezelfde dieren krijgt te zien na een langere tijd inloggen. Tijdens het bekijken van een dier voeg ik een `Date.now()` functie toe die bijhoudt wanneer de gebruiker heeft gekeken naar het dier, daarna telt de server af en als de tijd op nul staat, dan wordt deze automatisch verwijderd. Dit wordt berekent in miliseconden (1000), daarna omgezet naar seconden (60), dan minuten (60) en als laatste uren (120).

<p float="left">
  <img src=https://github.com/user-attachments/assets/25c77366-f646-458b-b9bc-163a1fb4c64a width= 490 height = auto/>
</p>

## Week 6
#### Favorites
Naast het feit dat mensen terug kunnen kijken naar hun recente dieren willen wij ze ook de optie geven om dieren op te slaan als hun favorieten. Zo kunnen mensen makkelijk en snel de dieren vergelijken waar zij aan denken om te adopteren. Om een dier op te slaan klikken ze op het knopje met een hartje, zodra ze die knop inklikken word het dier opgeslagen via een `./post` in `MongoDB` onder hun `userID`. Deze favorieten worden daarna laten zien op de `account pagina onder Favorites`.

<p float="left">
  <img src=https://github.com/user-attachments/assets/57e69b3c-7cd7-4bca-a7de-238b602bd83e width= 490 height = auto/>
</p>

#### Post a pet
Één van de belangrijkste functies van onze websites is dat jij jouw dieren ook kan uploaden naar de website. Op de account pagina hebben wij een section aangemaakt waar jij jouw dier kan uploaden met alle specifieke informatie die je op de website kan gebruiken. De informatie wordt doormiddel van een `.post(post-a-pet)` geupload naar `MongoDB` in de `customPets` collection. Deze custom pets werken precies hetzelfde als de pets uit de API, met dezelfde informatie en `ID tag`. Omdat zij dezelfde informatie delen als de API dieren, kunnen ze dus ook worden laten zien op de detail pagina.

<p float="left">
  <img src=https://github.com/user-attachments/assets/24413dc7-0ccc-4ade-a56f-faebfa8fd443 width= 490 height = auto/>
</p>

Naast het feit dat jij deze dieren kan uploaden, kan jij ze ook zien in de MyInfo section onder de MyPets header op de account pagina. Hier zie jij al jouw dieren in een kort maar krachtig overzicht.

<p float="left">
  <img src=https://github.com/user-attachments/assets/346b550d-1db1-4c6d-87d6-adb5b1a1a67a width= 490 height = auto/>
</p>

## Week 7
Dit was mijn minst actieve week omdat ik in deze week mijn special StoryTelling af moest ronden. Er moest nog zeer wat gedaan worden dus had ik met mijn team afgesproken dat ik in deze week wat meer op dat andere vak kon focussen.

Echter heb ik wel nog wat kleine codeer momenten gehad, maar niet iets opmerkbaar om hier te plaatsen...

## Week 8
#### Search profiles
Om gebruikers snel hun beste zoekopties te te laten vinden hebben wij ervoor gezorgd dat je jouw search profiles terug kan vinden op jouw profiel. Ook hier maken wij gebruik van een .post(save-answers) zodat deze objecten terug kunnen worden geroepen vanuit MongoDB. Al hun gekozen opties worden opgeslagen als String en worden daarna in .get('/account') gelezen als savedAnswers: user?.savedAnswers || []

<p float="left">
  <img src=https://github.com/user-attachments/assets/a78f764a-e00f-4999-b211-d1dbb821eaeb width= 490 height = auto/>
</p>

#### Header
Gebruikers moeten een snelle maar makkelijke manier hebben om tussen de pagina's te navigeren, dus heb ik een responsive header gemaakt met meerdere functies:
* Home button (Brengt de gebruiker naar "/index" of "/"
* Browse button (Brengt de gebruiker naar "/browse"
* Notificatie button (Als de gebruiker een dier liked krijgt de eigenaar een melding binnen dat die gebruiker zijn dier als favoriet heeft gekozen. Dit is belangrijk voor de matching functie)

<p float="left">
  <img src=https://github.com/user-attachments/assets/3a4f7e61-c5db-4d68-a3e7-02571ddca9e1 width= 490 height = auto/>
</p>

* Account drop down (Hier kan de gebruiker kiezen om naar de "/account" pagina de gaan of door uit te loggen via "/logout" met `req.session.destroy()`

<p float="left">
  <img src=https://github.com/user-attachments/assets/f5db9b59-7805-4144-805c-9249799eb29e width= 490 height = auto/>
</p>


#### Hot fixes
Verder heb ik deze week veel gewerkt aan hotfixes binnen de website. Er waren vaak issues met het mergen van de code waardoor wij steeds niet ons resultaat konden laten zien. Ook hebben wij feedback ontvangen die wij meteen hebben verwerken in onze website.

<p float="left">
  <img src=https://github.com/user-attachments/assets/f7ee847c-c750-4c7a-a5f3-efe3168be9da width= 490 height = auto/>
</p>

### Week 9
Dit was één van mijn drukste weken van het hele project. Ik wilde in deze week zo veel mogelijk code af krijgen zodat wij zo min mogelijk stress hadden bij het beeïndigen van dit project. Ik wilde wel nog wat belangrijke functies toevoegen aan te website...

#### Other users
Om mensen te laten mensen moet je natuurlijk wel contact kunnen hebben met elkaar, dus heb ik de otheruser/:id functie geschreven. Deze functie laat mensen andere bezoekers vinden via het notificatie systeem dat ik eerder heb beschreven in week 8. Om op een ander profiel te komen heb je twee mogelijkheden:
* Iemand heeft jouw dier geliked en jij krijgt hierdoor een melding van deze gebruiker (Als je op de melding klikt ga je naar dat profiel)
* Als jij een dier hebt geliked krijgt de eigenaar een melding binnen om jou toegang te geven tot zijn profiel, als hij op ja klikt kan jij zijn profiel zien.

Deze notificatie is ook een template die de userID van de afkomstige gebruiker meeneemt en daarmee jou de andere user laat renderen:
`        if (!otherId) return res.redirect('/login');`
            `const user = await userCollection.findOne({ _id: new ObjectId(otherId) });`
            `res.render('otheruser', {`
                `firstName: user.firstName || '',`
                `lastName: user.lastName || '',`
                `email: user.email || '',`
                `userStory: user.userStory || '',`
                `profileImage: user.profileImage || '',`
                `loggedIn: !!req.session.userID,`
                `favorites,`
                `myPets,`
                `createdAt: user.createdAt || null`
            `});`

Eenmaal op de andere pagina zie je gelimiteerde informatie over de andere gebruiker, maar wel genoeeg informatie om contact op te kunnen nemen met dit persoon uit interesse voor zijn huisdier

#### Likes fixen
Tijdens het afmaken van de website kwamen we tegen een probleem aan. Anna had een nieuwe verbeterde knop gemaakt om dieren te liken, maar dit kwam met de prijs dat het huidige systeem niet meer werkte, dus ik nam het op om de hele functie te repareren. Daarnaast gingen we de functie gelijk verbeteren door de refresh weg te halen en een undo button toe te voegen

<p float="left">
  <img src=https://github.com/user-attachments/assets/39a7ec6a-2fc6-4987-8d93-54f2c1d6901e width= 490 height = auto/>
<img src=https://github.com/user-attachments/assets/415621e2-5e9b-4ce5-a45c-d06666b4d575 width= 490 height = auto/>
</p>

#### Hotfixes
Verder heb ik mij gefocused deze week op wat kleine hotfixes tijdens het mergen van onze code op dev. Omdat wij best vaak samen werken aan een opdracht hebben we soms conflicten, maar deze zijn altijd op te lossen door samen naar code te kijken.


## Week 10

#### Responsiveness
Op veel verschillende pagina's heb ik ervoor gezorgd dat de view responsive was voor beide desktop en mobiel. Eerst was onze website grotendeels beschikbaar voor alleen desktop, maar uiteindelijk wilden wij ook dat deze site beschikbaar was op smallere schermen en mobiel. De pagina's/elementen die ik responsive heb gemaakt zijn:
* Login / Registreren
* Wachtwoord veranderen
* Account (Dus ook alle sections)
* Other user
* Search-form
* Search-form-results
* Index (Deels)
* Achtergrond
* Hamburger Menu
* Header
De andere pagina's waren al responsive of was iemand anders destijds mee bezig
<p float="left">
  <img src=https://github.com/user-attachments/assets/b7ecea21-ebbf-4994-8edd-b1408a968819 width= 590 height = auto/>
</p>


#### Dark mode
Op het allerlaatste moment heb ik op onze website dark mode verwerkt zodat gebruikers een nog betere ervaring hebben als zij onze website bezoeken. Uit beide ervaring en mini-interviews met andere mensen is mijn conclusie dat mensen liever dark mode gebruiken op hun apparaten dan light-mode. 
* Interview 1 (Vader): "Dark-mode voelt fijner op mijn ogen, als ik lees op mijn ipad dan heb ik ook altijd dark mode aan zodat ik niet blind wordt van de witte achtergrond" 
* Interview 2 (Vriendin): "Ik gebruik altijd dark-mode op alles, het velt veel fijner en natuurlijker. Kan dat ook op jullie website?
"
Om dit voor elkaar te krijgen hebben wij  in onze :root (Te vinden in de css bestanden) allemaal variabelen gemaakt voor kleuren binnen onze website. Zo hebben wij bijvoorbeeld in main{} een lichte achtergrond gebruikt, maar in dark mode hebben wij daar een donkere achtergrond. Dit is beide mogelijk met kleuren, maar ook met foto's.
Een voorbeeld daarvan is:
`main {background-image: PetMatch_Background.png`
`@media (prefers-color-scheme:dark) { main {background-image: PetMatch_Background_Darkmode.png}}`

<p float="left">
<img src=https://github.com/user-attachments/assets/29fa40a5-ce0e-44fa-9e1c-b0cbed649477 width= 490 height = auto/>
  <img src=https://github.com/user-attachments/assets/3f764332-56b9-40e7-9ef5-0278807a917b width= 490 height = auto/>
</p>

#### Mergen
Als laatste kwam het mergen van `dev` naar `main`, dit was best wel een moeilijke taak omdat er veel merge errors waren. Dit was gebeurd door een paar redenen:
* Rommelige laatste uploads
* Al bestaande files op main (Foute upload)

Na lang trouble shooten en fixen konden we eindelijk zeggen dat wij deze website hadden afgerond....

***


## Gedaan Per pagina
### `Algemeen`
Menu Button CSS (Bij 900px breedte veranders de nav in een hamburger menu)

### Notifications
* Stuur notificatie naar eigenaar van dier als iemand hun dier opslaat
* Eigenaar kan gebruiker toestemming geven tot profiel
* Andere persoon krijgt een nieuwe notificatie binnen met toegang

### Likes
* Mensen kunnen dieren liken en in hun favorieten opslaan op de account>favorites
* Mensen kunnen terug kijken, de detail pagina bezoeken en zelfs de favorite verwijderen

### Header
Buttons
- Home
- Browse
Dropdowns
- Notifications (Vraag toestemming om op iemands profiel te kijken)
- Account 
- Log out
Profile Image
- Laat de profiel foto zien van de huidige gebruiker

### Menu Button
- Buttons goed alignen (Display flex)

### Achtergrond
* De achtergrond art gemaakt
* Nightmode achtergrond gemaakt
* Phone achtergrond gemaakt

### Pull Requests
* Veel geholpen met pull requests
* Code gefixed waar veel errors in zaten
* Merge errors gefixed en verbeterd

### Code
* Eind code gemerged
* Minify

## `Login Pagina`
* Login (Get info van MongoDB)
* Registreer (InsertOne naar MongoDB)
* Password change (UpdateOne naar MongoDB)
* CSS voor alle drie

## `Account pagina`
MyInfo
- Edit profile (Image[border-radius: 50%], Name, Story)
- My Pets
Recently Viewed
- Max 5
- Zelfde stijl als browse.ejs
Favorites
- Een hele lijst van alle favorites die jij hebt uitgekozen
- Je kan deze favorites ook verwijderen
- Als je deze favorites toch weer terug wilt hebben krijg je een undo button
Post a Pet
- Meerdere foto's toevoegen
- Naam geven
- General Info (Breed, Type, Size, Gender, Age, Castrated, Coat, Has Shots)
- Living Situation (Good with: Children, Dogs, Cats. Is Alone Often)
- Pet Personality (Is Active, Housetrained, Comfortable with Strangers, Playful, Paired with Another Pet)
- Description 
Search Profiles
- Show created profiles from FindMyMatch()
- Load Search
- Delete Search
CSS
* Dark-mode css
* Responsive


## `Browse Pagina`
* Dark-mode css
* Like button toegevoegd (Alleen code, css is door Anna gedaan)

## `Search-Form`
* Dark-mode css
* Responsive
* Minor CSS changes (Voor beter toegankelijkheid)

## `Search-Form-Results`
* Dark-mode css
* Responsive
* Minor CSS changes (Voor beter toegankelijkheid)
* FindMyMatch() fix (De search functie deed het niet meer)

## `Index`
* Dark-mode css
* Responsive
* Minor CSS changes (Voor beter toegankelijkheid)
* Like button toegevoegd (Alleen code, css is door Anna gedaan)

## Feedback

### `Feedback sessie 1`
Tijdens de eerste feedback sessie konden wij gelijk onze eerste versie van een werkende website laten zien. De docenten waren onder de indruk maar gaven het volgende als feedback mee:
* Houd de website consistent, er zijn veel verschillende stijlen in de pagina's. Zorg ervoor dat kleuren goed zichtbaar zijn, pas dit zo nodig aan.

Als antwoord zijn wij meteen Figma ingegaan om een standaard huisstijl te ontwikkelen. Wij begonnen met flink wat verschillende kleuren en zijn hiermee gaan testen om te kijken wat het beste leesbaar was op verschillende achtergronden. Uiteindelijk zijn wij geëindigd met een huisstijl van vier verschillende kleuren.

### `Feedback sessie 2`
Feedback sessie 2 
In de tweede feedback sessie hebben wij een website kunnen laten zien die meer consistent is in zijn stijl en een stuk meer functies had. De docent keek wel naar de planning en had het volgende als feedback:
* Zorg dat jullie weten wat belangrijk is en doe dit eerst voordat jullie allemaal extra's gaan toepassen. Anders krijgen jullie niet af wat jullie af willen hebben. Stel prioriteiten in.

Wij waren het hier mee eens en hebben een lijstje opgesteld met prioriteits functies die wij aan het eind van de periode absoluut af willen hebben:
* Account pagina - Wij willen hiervoor de account informatie, recent bekeken, favorieten en post a pet functies af hebben.
* Browse - Wij willen de gebruiker dieren laten bekijken, kunnen filteren, favorieten en zelfs een zoek profiel aan kunnen laten maken zodat zij meer gericht kunnen zoeken.
* Home - De gebruiker moet aankomen op een vrolijke maar duidelijke home pagina die uitnodigt  om verder te ontdekken op de website. Je krijgt hier aan paar suggesties voor binnen de website.
* Inlog/registreren - De gebruiker moet een account aan kunnen maken, in kunnen loggen en zelfs hun wachtwoord kunnen veranderen.

### `Feedback sessie 3`
Feedback sessie 3
Tijdens de derde feedback sessie moesten wij ons huidige product presenteren voor de klas zodat wij van beide de docenten en medeleerlingen feedback konden krijgen.
Ons eerste feedbackpunt, van de docent, was dat onze buttons op de account pagina niet duidelijk naar voren kwamen dit maakte de gebruikers ervaring minder prettig. 

Dit hebben wij gelijk aangepakt door een `button::hover` toe te voegen aan de knoppen. Ook hebben wij in de css een cursor: pointer toegevoegd zodat je duidelijk kan zien dat de knop clickable is.

### `Feedback sessie 4`
Feedback sessie 4
Tijdens de vierde feedback sessie kreeg ik te horen at onze website er al heel goed voor stond. Iedereen in het groepje kreeg wat andere feedback sinds we allemaal aan andere onderdelen hebben gewerkt.

Mijn feedback was dat ik wat meer op de CSS moest focussen van de account pagina. Op dit moment zag het er wat basic uit en niet zoals een website normaal heeft. Dus ik ben gelijk bezig geweest in de CSS en heb een nieuwere versie weten te maken die gebruikersvriendelijk is en veel beter ingedeeld is.









