# Anna Tolhuis haar werk map
In deze productbiografie documenteer ik mijn bijdragen aan het project, van conceptontwikkeling tot prototypen. Ik begin mijn documentatie vanaf week 3, omdat toen de groepsindeling en daadwerkelijke samenwerking van start ging. Dit document beschrijft mijn persoonlijke werkproces per week, inclusief feedback en mijn reflecties daarop.

## Week 3 - Brainstorm & Job Stories
### Mijn ideeën 
Matching site voor bakken:
Op deze site kunnen mensen recepten delen voor al hun zelfgemaakte sweat treats. Op hun voorkeuren kunnen de mensen aan elkaar gekoppeld worden en zo ook tips en tricks delen.

Musea matchen:
Op deze site kunnen gebruikers hun perfecte match vinden op gebied van musea, maar ook een buddy vinden om samen naar dat musea toe te gaan.

Winkel matchen:
Op deze site kunnen gebruikers op gebied van kleding stijl hun beste winkel matches vinden en andere gebruikers met dezelfde stijl om zo samen een leuk dagje winkelen te plannen.

###Job story's

**De oudere gebruiker**
Zoekt een rustig, ouder huisdier en wil dit eenvoudig kunnen vinden via duidelijke filters en een overzichtelijke, eenvoudige interface. Belangerijk is dat de gebruiker dit makkelijk kan vinden en het ook goed en duidelijk leesbaar is.

**De dierenvriend**
Wil meerdere favoriete dieren kunnen opslaan en meldingen ontvangen over beschikbaarheid. Zo blijft hij op de hoogte en kan hij snel reageren als er een match vrijkomt.

**Het gezin**
Zoekt een gezinsvriendelijk huisdier dat kindvriendelijk, speels maar ook goed te begeleiden is. Filters op energieniveau, leeftijd en gedrag helpen hen de juiste keuze te maken.

**De fokker of verzorger**
Wil eenvoudig dieren kunnen aanbieden met foto's en kenmerken via een uploadformulier. Zo kunnen ze snel en overzichtelijk een dier presenteren aan geïnteresseerde gebruikers.

## Week 4 - Wireframes, Styling & Mi-Fi
### Wire frames (Detail pagina)
Als basis voor het goed kunnen structureren van de detail pagina heb ik een wire frame gemaakt. Zo kregen wij als groep een goed idee van wat waar zou kunnen te komen staan en ook elkaar feedback geven op waarom iets goed werkt en waarom niet. Ik heb vooral gelet op of:
-	De wireframe een duidelijke contentstructuur en gebruikersflow toont.
-	De wireframe een overzichtelijke plaatsing van elementen: foto’s, eigenschappen en knoppen bevat.
-	Zorgt de indeling er voor dat gebruikers straks direct begrijpen wat ze zien en hoe ze kunnen handelen. 

### Styling
**Inspiratie**
Voor PetMatch staat een gebruiksvriendelijke, toegankelijke en warme uitstraling centraal. We hebben onderzocht hoe vergelijkbare platforms visuele elementen inzetten, en gekozen voor een stijl die rust, zachtheid en betrouwbaarheid uitstraalt. We willen geen drukke visuals, overmatige kleurwisselingen of speelse typografie, maar juist een rustige strakke uitstraling.

**Kleueren palet**
Het kleurenpalet is zorgvuldig gekozen met leesbaarheid, toegankelijkheid en focus in gedachten:
Paars/ Blauw - #90A5EC
Oranje - #F47429
Zwart - #645D5D
Wit - #EAEAEA

**Vorm**
-	Ronde vormen: zorgen voor een vriendelijke uitstraling
-	Strakke lay-out: visueel rustig, ondersteunt volwassen en serieuze doelgroep
-	Dierlijke elementen: subtiele iconen of illustraties (bijv. pootafdruk, oren) voor herkenning zonder kinderlijk over te komen

**Merk identiteit**
-	Naam: PetMatch
-	Slogan: “Find your purr-fect match with PetMatch!”
-	Visie: “Discover your ideal pet companion through our tailored matching algorithm that considers your lifestyle and preferences.”
-	Missie: “At PetMatch, we simplify pet adoption by connecting you with your ideal furry friend through a smart, personalized platform. Together, we create joyful, lasting relationships while giving shelter animals the loving homes they deserve.”

**Doelgroep**
Onze primaire doelgroep zijn gebruikers van 25 jaar en ouder.
Deze keuze is gebaseerd op de veronderstelling dat zij vaker zelfstandig beslissen over huisdieraanschaf én bewust zoeken naar betrouwbare platforms. Het design speelt hierop in met een volwassen, rustgevende stijl.

### Mi-fi
Voor de login-, registratie- en homepage heb ik extra aandacht besteed aan visuele consistentie en styling. Denk aan button stijl, invoervelden en visuele hiërarchie. Het doel was om een beter idee te krijgen van hoe we consistentie in de website konden krijgen en hoe we de leegte in de login en registratie pagina konden ver komen.

**Reflectie:**
Deze fase hielp ons als team om het fundament te leggen van de site-structuur. We konden elkaars ideeën bespreken en combineren.

## Week 5
**Fave page**
Voor de favoriete pagina willen we gebruik maken van de search filter functie, om zo de gebruiker een makkelijkere manier gegeven bij dieren te komen. We konden dit ook doen bij de browse pagina, maar hier staan zoveel dieren dat het behoorlijk zwaar gaat zijn voor de zoek functie en wij dan ook niet weten of de gebruiker wel met het juiste resultaat gaat komen. Ook voelde dit overbodig door onze ruime filter opties.

**Basis**
Voor de basis heb ik eerst zelf een paar verzonnen dieren neer gezet om te kijken of ik de search functie kon laten werken zonder gekke dingen en foutmeldingen. Dit ging heel goed aangezien het ook eigenlijk maar 2 regels coden is waarin je gebruik maakt van een array die kijkt naar de kenmerken waar je op kan zoeken. Voor mijn voorbeeld heb ik naam gedaan en type dier, zoals bijvoorbeeld hond. Dit heb ik gedaan, omdat dit veel voorkomende eigenschappen zijn waar een gebruiker op zou kunnen gaan zoeken.

## Week 6
## Detail page
### De api aanroepen
Om de detail pagina voor 1 dier te krijgen maak ik gebruik van het aanroepen van :id in mijn code's dit roept dan bij de vieuw het specifieken dier aan. Om dit werkende te krijgen via de browse moet dit met `<a href="/detail/<%= pet.id %>"></a>` inplaats van id, omdat dit anders letterlijk linkt naar een lege pagina inplaats van het aan geklikte dier. Ik liep hier in vast, maar heb dus uiteindelijk dit als de oplossing gevonden in wat ik fout deed.

### De styling
Ik vond het belangrijk om de trait list op basis van de filters boven in te zetten, omdat gebruikers dan de basis traits van de dieren kunnen zien. Ook leek het mij handig om hierbij door te linken naar soort gelijken dieren met deze filters, maar dat wil ik nog verder gaan onderzoeken. 

### Waarin ik vast liep
Elk dier heeft een omschrijving maar hier van krijg ik een minimale omschrijving van ongeveer 100 leestekens. Hierdoor wordt de tekst af gekapt alsof het een klein voorproef tekstje is. Dit wil ik uiteraard liever niet want het is onderdeel van een detail pagina, een pagina waar de gebruiker juist alle beschikbare informatie over het dier zou moeten kunnen vinden.

**Reflectie:** Door een fout in de linkstructuur te ontdekken leerde ik het belang van route-afhandeling beter begrijpen. 

## Week 7
## Like function
### Animatie
Op onze website maken we veel gebruik van een like functie. Hier heb ik doormiddel van CSS en JS een animatie aan toegevoegd. De animatie werkt doormiddel van 1 afbeelding met 28 delen waar doormiddel met CSS er door heen gescrold wordt. In de JavaScript heb ik er voor gezorgd dat doormiddel van een click hij actief gaat werken. Dit moet uiteraard ook worden gelinkt aan het toevoegen van de favoriete pagina. Om dit te laten werken heb ik een Try catch functie toegevoegd in mijn JS.

## Week 8
### De detail pagina
**Foto slider**
Omdat de dieren in de API meerdere foto's hebben, wilden we een fotogalerij-slider toevoegen aan de detailpagina. In eerste instantie genereerde ik handmatig vier afbeeldingen en plaatste deze in een slider. Tijdens een feedbacksessie kreeg ik echter de tip om gebruik te maken van het feit dat de foto's al als array beschikbaar zijn in de API. Hierdoor kon ik de afbeeldingen dynamisch genereren, wat het proces efficiënter en schaalbaarder maakte.

Daarnaast werd aangeraden om de slider toegankelijker te maken. Op basis van die feedback heb ik functionaliteiten toegevoegd zoals:

* Scrollen door de foto's met een muis of trackpad
* Navigeren met de pijltoetsen (← →) op het toetsenbord

**Responsive design**
In het begin hebben we vooral gefocust op de desktopversie van de website, omdat dat het uitgangspunt was in onze planning. Later kregen we er nog een extra week bij, en toen werd het ook de bedoeling dat de site goed werkte op mobiel.

Daarom ben ik aan de slag gegaan met het responsief maken van de detail pagina. Met behulp van media queries, flexbox en grid heb ik ervoor gezorgd dat de layout zich automatisch aanpast aan verschillende schermformaten. Zo ziet de site er nu ook netjes uit en werkt hij goed op telefoons, tablets en desktop.

**Reflectie:** Accessibility verbeteren via input van feedbacksessies maakte de interface direct beter bruikbaar.

## Week 9
## Like functie
### Zonder herladen
De website herlade daarentegen nog wel de pagina en hield het hartje niet roze. Dus ook deze functie hebben we toegevoegd doormiddel van `heartIcon.addEventListener('click', async e => {
    e.preventDefault();` aan de JS toe te voegen. Maar om alles te laten werken moest er in de server ook deze regel worden toegevoegd `            // ✅ Fetch favorite pet IDs
            const favoritePetIds = userId ? await getFavoritesForUser(userId) : [];
    
            res.render('detail', { pet, favoritePetIds }); // ✅ Pass them to EJS
        } catch (err) {
            console.error("Error in /detail route:", err);
            res.status(500).send('Error fetching pet details.');
        }`
### Waar liep ik tegen aan
Dit werkte half en wilde niet werken op de browse pagina en andere pagina's dus heb ik dit uiteindelijk ook doorgegeven aan mijn team genoten die hebben het opgepakt en hebben het ook op de andere pagina's werkende gemaakt.

**Reflectie:** Samenwerking in het team zorgde ervoor dat technische problemen breder en sneller opgelost werden.

## Week 10
Teams meeting om alle laatste dingen na te lopen zorgen dat alles werkt zorgen dat alle CSS is gecomprimeerd. Wij hebben dit zo gedaan, zodat we elkaar konden ondersteunen in dit proces waar nodig.  

**Reflectie:** Samen afmaken gaf rust en controle. Goede afsluiting van het proces.

## feedback
### feedback sessie 1 - Consistentie en een beter kleur contrast
hou je ontwerp consistent en zorg dat kleuren goed zichtbaar zijn pas dit zo nodig aan.

### feedback sessie 2 - Structuur in ons werk
Zorg dat jullie weten wat belangrijk is en doe dit eerst voor jullie allemaal extra's gaan toepassen.

### feedback sessie 3 - Search profile verbeteren
Ons eerste feedback was dat onze buttons op de account pagina niet duidelijk naar voren kwamen dit maakte de gebruikers ervaring minder prettig.

Onze tweede feedback was dat het zoek profiel onderdeel gebruikers vriendelijker moest, omdat deze op het moment gewoon te lang is en er geen bevestiging button aanwezig was. Als tip kregen wij hier voor om het te houden bij ongeveer 5 vragen en het toevoegen van een bevestig mijn keuze bij elke vraag. Zo is ook de pagina waar je al je keuzes kan aanpassen overbodig en levert het een prettigere ervaring.

### Feedbacksessie 4 – Toegankelijkheid op de slider
De feedback:
In de vierder sessie werd mij meer gericht naar een toegankelijk design met namen op mijn foto slider.  

De aanpak na de feedback:
Een optie toegevoed om door de slider heen te scrollen met een muis of trackpad.
Een optie toegevoegd om met de arowkeys < > naar rechts en links te gaan door de slider heen.

