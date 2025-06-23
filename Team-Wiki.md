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
## 3.2 Visueel communiceren
## 3.3 Stijlgids


# 4. Prototypen
## 4.1 Prototypeontwikkeling
## 4.2 Documentatie


# 5. Evalueren
## 5.1 Productfeedback


# 6. Samen ontwerpen
## 6.1 Feedback op teamrol
## 6.2 Hulp vragen


# 7. Georganiseerd ontwerpen
## 7.1 Projectplanning
## 7.2 Verslaglegging


# 8. Professioneel ontwerpen
## 8.1 Zelfreflectie
## 8.2 Presenteren


# 9. Vakkundig ontwerpen
## 9.1 Standaarden
