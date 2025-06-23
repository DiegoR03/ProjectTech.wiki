# Week 1:

## Job stories:

### De Familiegebruiker
Wanneer ik een huisdier wil adopteren en mijn gezin moet betrekken bij de beslissing,  
wil ik een functie in de app die het mogelijk maakt om dierenprofielen te delen met mijn gezinsleden,  
zodat we samen kunnen bespreken welk huisdier we willen adopteren en er een gezamenlijke beslissing genomen kan worden.

### De Verantwoordelijke Dierenliefhebber
Wanneer ik geïnteresseerd ben in het adopteren van een huisdier,  
wil ik gedetailleerde informatie kunnen vinden over de gezondheid, het gedrag en de vereisten van het dier,  
zodat ik er zeker van ben dat ik het dier de juiste zorg kan bieden en het een goed thuis kan geven.

### De Ervaren Dierenbezitter
Wanneer ik een tweede of derde huisdier wil adopteren,  
wil ik kunnen filteren op dieren die specifieke gedragskenmerken of behoeften hebben die passen bij mijn ervaring met huisdieren,  
zodat ik zeker weet dat het nieuwe huisdier goed in mijn bestaande situatie past en ik het juiste niveau van zorg kan bieden.

# Week 2:
- De Petfinder API onderzocht. Ik heb gekeken naar welke endpoints beschikbaar zijn, hoe authenticatie werkt via OAuth2 en wat de limieten en vereisten van de API zijn.

- Een eerste schets en wireframe gemaakt voor de Browse pagina, inclusief lay-outopties voor het tonen van dierenkaarten met afbeelding, naam en kerninformatie. Ik had de keuze om dit als lijstweergave of gridweergave te doen; ik koos voor grid voor visuele aantrekkelijkheid.

# Week 3:
- De API succesvol verbonden met het project door gebruik te maken van `fetch()` met een gegenereerde token.
- Filtering geïmplementeerd op de Browse pagina. Hierbij heb ik de parameters van de API (zoals type, size, age) gekoppeld aan UI-elementen (zoals dropdowns). Andere opties die ik overwogen waren sliders en checkboxes, maar dropdowns boden de meest directe controle voor nu.

# Week 4:
- Verbonden met MongoDB om gebruikersdata zoals favorieten en profielinformatie op te slaan. Hiervoor gebruikte ik `express-session` en de `mongodb` driver in Node.js.
- Paginatie toegevoegd op de Browse pagina door API-aanvragen in batches op te halen en lokaal in sessie op te slaan. Ik had ook kunnen kiezen voor dynamisch laden met infinite scroll, maar koos voor paginatie vanwege controle en betrouwbaarheid.

# Week 5:
- De Search Form pagina ontworpen als multi-step wizard. Elke stap stelt een vraag aan de gebruiker. Ik heb dit gedaan met server-side rendering en sessie-opslag voor het bewaren van antwoorden. Overwogen opties waren client-side localStorage of query parameters, maar sessions gaven meer controle.

# Week 6:
- De results-search-form pagina ontworpen. Hier worden alle antwoorden van de gebruiker overzichtelijk weergegeven en kunnen ze bewerkt worden. Ik maakte onderscheid tussen een statische weergave en een edit-modus met radio buttons.

# Week 7:
- De Find My Match pagina ontworpen, waarbij de resultaten van het algoritme in kaarten worden weergegeven.
- Een persoonlijk match-algoritme geschreven dat meerdere factoren weegt (zoals woonsituatie, activiteit, voorkeuren). Ik had ook een externe ML-oplossing kunnen verkennen, maar koos voor een transparante, zelfgeschreven aanpak voor maximale controle.

# Week 8:
- De feedback op het zoekprofiel formulier verwerkt door het aantal vragen in te korten. Ik heb dus de accuraatheid van de Find My Match gecompromitteerd voor een vlottere user experience. 

# Week 9:
- De Browse pagina aangepast van traditionele paginatie naar een **infinite scroll**-systeem met **lazy loading**. Hierdoor worden dierenkaarten automatisch geladen tijdens het scrollen, wat zorgt voor een modernere en vloeiendere gebruikerservaring.  
- Deze keuze maakte ik op basis van eerdere feedback over het "klikken op pagina's", dat onhandig aanvoelde op mobiel. Infinite scroll voorkomt deze extra actie en maakt het gebruik intuïtiever.

# Week 10:
- Op de homepage een sectie toegevoegd met **Recently Added Pets** om gebruikers direct nieuw beschikbare dieren te tonen. Dit maakt de app levendiger en actueler.
- Daarnaast heb ik op de kaarten van de dieren de **lange namen ingekort** om visuele uniformiteit in het grid te behouden. Lange namen zorgden er namelijk voor dat sommige kaarten uitrekten, wat het geheel rommelig maakte.
