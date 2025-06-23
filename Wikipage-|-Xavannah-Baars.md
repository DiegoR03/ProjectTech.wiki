# 1. Oriënteren en conceptualiseren

# 2. Prototype ontwikkeling

# 3. Documentatie per week 

## Week 1: Introductie
We zijn gestart met het inrichten van onze ontwikkelomgeving: het herhalen van JavaScript, installeren van NodeJS en vertrouwd raken met de terminal. Tegelijk heb ik de eerste schetsen in Figma opgezet voor de homepage en het grid-systeem getest. Zo wist ik al snel welke tooling (VS Code, Live Server-plugin) ik zou gebruiken om vanaf dag 1 zowel code als ontwerp naast elkaar te kunnen zien.

## Week 2: Opzetten server
Terwijl we de NodeJS-server bouwden en de benodigde npm-packages installeerden, heb ik parallel een statische assets-map aangemaakt waarin onze wireframes en style-guide-bestanden werden opgeslagen. Daardoor konden we onze mock-ups direct in de browser inladen en beoordelen, wat de feedback­loop tussen ontwerp en front-end aanzienlijk versnelde.

## Week 3: MongoDB & Privacy
Bij het opzetten van de database hebben we nagedacht over welke velden écht nodig zijn in ons gebruikersprofiel. Ik ontwierp daarom in Figma een vereenvoudigd registratieformulier met minimale data-invoer, duidelijke labels en inline-helpteksten. Deze keuzes zijn terug te zien in zowel de wireframes als de live form-components die ik heb gebouwd.

## Week 4: Security
De security-workshop inspireerde mij om in het ontwerp alvast rekening te houden met fout- en succes-states. Ik maakte ontwerpen voor “Wachtwoord vergeten” en “Account geblokkeerd” en werkte uit hoe we feedback-berichten (toasts/alerts) consistent in ons design-system opnemen. Die componenten heb ik direct in de style guide opgenomen, met varianten voor succes, waarschuwing en fout.

## Week 5: Huisstijl
Deze week stond in het teken van het visuele merk. Ik stelde moodboards samen, experimenteerde met kleurstalen en legde de combinatie van roest-oranje en diepblauw vast. Daarnaast heb ik een complete typografieschaal in Montserrat uitgewerkt (van hero-kop tot bodytekst) en in Figma componenten gemaakt voor buttons, inputs en cards.

## Week 6: Responsive Design
Met onze style guide als uitgangspunt heb ik alle hoofdschermen geporteerd naar mobiele breakpoints (320 px, 768 px, 1440 px). Ik testte in Figma en implementeerde vervolgens in code media queries, CSS Grid en Flexbox, zodat typografie en componenten soepel meeschalen zonder hiërarchie te verliezen.

## Week 7: Verder Uitbouwen
Op basis van tussenresultaten en feedbacksessies verfijnde ik de homepage: nieuwe card-layouts, aangepaste knoppengrootte en subtiele hover-animaties. Ook heb ik de ListJS-search op de accountpagina geïntegreerd, waarbij ik de zoekinput en resultatenlijst toonvast maakte.

## Week 8: Huisstijl Aanpassen
Na een usability-test paste ik contrastverhoudingen aan (WCAG-checks) en verving ik icon-sets door uniforme lijniconen. Ook voegde ik in de componentbibliotheek toggles toe voor dark/light mode, zodat we beide thema’s vanaf de basis konden ondersteunen.

## Week 9: Evaluatie & Animaties
In de laatste week rondde ik alle micro-animaties af: fade-ins voor afbeeldingen, hover-effects op menu-items en een bounce bij succesvolle form-submits. Tot slot optimaliseerde ik assets (Lighthouse-scores) voor een snel en vloeiend prototype.

# 4. Feedback 

Ik kon helaas zelf niet aanwezig zijn bij de feedbacksessies omdat ik het niet goed ingepland had met werk maar gelukkig heeft mijn groepje alles netjes genoteerd waardoor ik ook wist wat voor feedback we gekregen hadden.

## Visuele toegankelijkheid
­We kregen te horen dat ons kleurcontrast te laag was. Ik paste de huisstijlkleuren aan voor betere leesbaarheid en inclusie van slechtzienden.

## Prioriteiten stellen
­Men adviseerde eerst het concept helder te definiëren vóór het uitrollen van functionaliteiten. We maakten een taakverdeling om overzicht te behouden.

## Gebruiksvriendelijkheid accountpagina
­De accountknoppen waren onduidelijk. Ik veranderde ze in tabjes met oranje highlight op de actieve sectie, zodat navigatie intuïtiever is.

## Toegankelijkheid detailpagina
­De foto-sliderpijltjes waren slecht zichtbaar voor slechtzienden. Ik paste kleuren, lettertype en margins aan én liet de pijltjes oplichten in huisstijlkleur.

## Onderlinge feedback
­Regelmatig vroegen we aan elkaar feedback op ontwerpkeuzes, wat veel verschillende inzichten opleverde en gemaakte aannames exposed.

# 5. Reflecteren