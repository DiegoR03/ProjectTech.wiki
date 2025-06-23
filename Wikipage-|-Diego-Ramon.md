## Hier komt het werk van Diego Ramon

## Ideeën:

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


## Wireframes

### Register Pagina
#### Desktop
<p float="left">
  <img src=https://github.com/user-attachments/assets/e8a1b3b0-fd3a-4279-9596-b30c6209e3a7 width= 490 height = auto/>
</p>

#### Mobile
<p float="left">
  <img src=https://github.com/user-attachments/assets/997fd7e9-8e95-490c-962b-2f48e4994194 width= 200 height = auto/>
</p>

### Login Pagina
#### Desktop
<p float="left">
  <img src=https://github.com/user-attachments/assets/61515765-78b8-467e-9d6e-6d1420b346cb width= 490 height = auto/>
</p>

#### Mobile
<p float="left">
  <img src=https://github.com/user-attachments/assets/069333c1-4d6f-4d9b-8a0b-14ecd2092fa6 width = 200 height = auto/>
</p>

# Gedaan Per pagina
## Algemeen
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

## Login Pagina
* Login (Get info van MongoDB)
* Registreer (InsertOne naar MongoDB)
* Password change (UpdateOne naar MongoDB)
* CSS voor alle drie

## Account pagina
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


## Browse Pagina
* Dark-mode css
* Like button toegevoegd (Alleen code, css is door Anna gedaan)

## Search-Form
* Dark-mode css
* Responsive
* Minor CSS changes (Voor beter toegankelijkheid)

## Search-Form-Results
* Dark-mode css
* Responsive
* Minor CSS changes (Voor beter toegankelijkheid)
* FindMyMatch() fix (De search functie deed het niet meer)

## Index
* Dark-mode css
* Responsive
* Minor CSS changes (Voor beter toegankelijkheid)
* Like button toegevoegd (Alleen code, css is door Anna gedaan)

## Prototype ontwikkeling
### Login/Register Page
De eerste pagina die ik ging uitwerken was de Login pagina. Hier kunnen gebruikers inloggen met hun email-adres en hun eigen gekozen wachtwoord. Zoals hierboven te zien is ben ik begonnen met het uitwerken van wireframes (Zie de wireframes van eerder op deze pagina) voor deze pagina. Daarna ben ik begonnen met het uitwerken van de eerste EJS code waar een ‘POST’ form in zit verwerkt. Deze form checkt of de informatie die is ingevoerd overeenkomt met de data van de bestaande gebruiker; daarna wordt de gebruiker ingelogd.

<p float="left">
  <img src=https://github.com/user-attachments/assets/26f6c242-b94b-47de-984b-51453111f8bc width= 490 height = auto/>
</p>

Ook heb ik een tweede gedeelte toegevoegd om te registreren. Hier kan de gebruiker een account aanmaken met zelf ingevulde informatie. Deze informatie wordt opgeslagen in een MongoDB collectie genaamd 'Users' doormiddel van een '/POST' en 'action=/register' functie zodat de gebruiker deze informatie weer aan kan roepen bij het inloggen.

<p float="left">
  <img src=https://github.com/user-attachments/assets/3cc6ef48-940f-4585-8ea2-1a9baf41dfc7 width= 490 height = auto/>
</p>

### Wachtwoord veranderen
Nadat ik klaar was met de login pagina kwam ik er al snel achter dat mensen hun wachtwoord niet konden veranderen zonder een heel nieuw account aan te maken. Dus heb ik de styling van de login pagina gebruikt om een pagina te maken om het wachtwoord aan te passen. Als je jouw: 
* Emailadres
* Nieuw wachtwoord
* Herhaling nieuw wachtwoord
invult, dan wordt jouw wachtwoord geupdate in de MongoDB collection met een FindOne functie. Die zoekt jouw email adres op en veranderd het wachtwoord van jouw account.

<p float="left">
  <img src=https://github.com/user-attachments/assets/a6a8a1c0-dd9b-4add-9968-d0f90b77b7ec width= 490 height = auto/>
</p>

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
  <img src=https://github.com/user-attachments/assets/4615d470-505e-490c-ac20-627a1e4b9726 width= 490 height = auto/>
</p>

#### Recently Viewed
Eenmaal klaar met de MyInfo pagina, wilde wij terug zien welke dieren wij, als gebruiker, hadden bekeken op de website. Zo voorkom je dat iemand een dier heeft gevonden, maar het later niet meer terug kan vinden. Hiervoor heb ik een aparte tab gemaakt waar alle `recente dieren` zich vinden. Om het overzichtelijk te houden, heb ik ervoor gekozen om `maximaal vijf recente dieren` te laten zien. Dit is mogelijk vanwege de `Slice()` functie.

<p float="left">
  <img src=https://github.com/user-attachments/assets/535cc1a5-73e2-431a-9e5e-6750cb829bfd width= 490 height = auto/>
</p>

Ook worden deze recente dieren verwijderd na `120 uur (vijf dagen)` zodat het niet te rommelig wordt, en zodat je niet dezelfde dieren krijgt te zien na een langere tijd inloggen. Tijdens het bekijken van een dier voeg ik een `Date.now()` functie toe die bijhoudt wanneer de gebruiker heeft gekeken naar het dier, daarna telt de server af en als de tijd op nul staat, dan wordt deze automatisch verwijderd. Dit wordt berekent in miliseconden (1000), daarna omgezet naar seconden (60), dan minuten (60) en als laatste uren (120).

<p float="left">
  <img src=https://github.com/user-attachments/assets/25c77366-f646-458b-b9bc-163a1fb4c64a width= 490 height = auto/>
</p>


#### Favorites
Naast het feit dat mensen terug kunnen kijken naar hun recente dieren willen wij ze ook de optie geven om dieren op te slaan als hun favorieten. Zo kunnen mensen makkelijk en snel de dieren vergelijken waar zij aan denken om te adopteren. Om een dier op te slaan klikken ze op het knopje met een hartje, zodra ze die knop inklikken word het dier opgeslagen via een `./post` in `MongoDB` onder hun `userID`. Deze favorieten worden daarna laten zien op de `account pagina onder Favorites`.

<p float="left">
  <img src=https://github.com/user-attachments/assets/470b3397-f23c-4c4d-8a80-5e6c39e92369 width= 490 height = auto/>
</p>

#### Post a pet
Één van de belangrijkste functies van onze websites is dat jij jouw dieren ook kan uploaden naar de website. Op de account pagina hebben wij een section aangemaakt waar jij jouw dier kan uploaden met alle specifieke informatie die je op de website kan gebruiken. De informatie wordt doormiddel van een `.post(post-a-pet)` geupload naar `MongoDB` in de `customPets` collection. Deze custom pets werken precies hetzelfde als de pets uit de API, met dezelfde informatie en `ID tag`. Omdat zij dezelfde informatie delen als de API dieren, kunnen ze dus ook worden laten zien op de detail pagina.

<p float="left">
  <img src=https://github.com/user-attachments/assets/b3f30bea-6588-4d51-ba5e-7b09a152bb07 width= 490 height = auto/>
</p>

Naast het feit dat jij deze dieren kan uploaden, kan jij ze ook zien in de MyInfo section onder de MyPets header op de account pagina. Hier zie jij al jouw dieren in een kort maar krachtig overzicht.

<p float="left">
  <img src=https://github.com/user-attachments/assets/f6b764f4-51b8-4a10-8cdd-a837c6219b6b width= 490 height = auto/>
</p>

## Feedback

#### Sessie 1
Tijdens de eerste feedback sessie konden wij gelijk onze eerste versie van een werkende website laten zien. De docenten waren onder de indruk maar gaven het volgende als feedback mee:

`Houd de website consistent, er zijn veel verschillende stijlen in de pagina's. Zorg ervoor dat kleuren goed zichtbaar zijn, pas dit zo nodig aan.`

Als antwoord zijn wij meteen Figma ingegaan om een standaard huisstijl te ontwikkelen. Wij begonnen met flink wat verschillende kleuren en zijn hiermee gaan testen om te kijken wat het beste leesbaar was op verschillende achtergronden. Uiteindelijk zijn wij geëindigd met een huisstijl van vier verschillende kleuren.

#### Sessie 2

#### Sessie 3

#### Sessie 4

## Per week

### Week 3

### Week 4

### Week 5

### Week 6

### Week 7

### Week 8

### Week 9

### Week 10










