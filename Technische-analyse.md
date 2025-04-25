# Technische Analyse – Dierenasiel Zoeksite

## Doel
Een website waarop gebruikers dieren kunnen zoeken die passen bij hun voorkeuren. De data komt uit een zelfgebouwde backend of een externe API. Gebruikers kunnen filteren op o.a. soort, leeftijd, karakter en locatie.

---

## 1. API-koppeling – Opties

### Optie A: Zelf backend bouwen
- Gebruik **Node.js** met **Express.js**.
- Zet een database op met **MongoDB** of **PostgreSQL**.
- Voorzie de volgende REST API-routes:
  - `GET /dieren` – lijst van dieren, met filters via query parameters
  - `GET /dieren/:id` – details van één dier
  - `POST /dieren` – nieuw dier toevoegen
  - `PUT /dieren/:id` – dier aanpassen
  - `DELETE /dieren/:id` – dier verwijderen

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

## 2. Filterfunctionaliteit – Opties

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

## 3. Matchlogica – Opties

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
| Gebruikerservaring     | Persoonlijk      | Strikt       |


