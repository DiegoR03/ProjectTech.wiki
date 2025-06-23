# Anna Tolhuis haar werk map

## Brainstorm
Matching site voor bakken:
Op deze site kunnen mensen recepten delen voor al hun zelfgemaakte sweat treats. Op hun voorkeuren kunnen de mensen aan elkaar gekoppeld worden en zo ook tips en tricks delen.

Musea matchen:
Op deze site kunnen gebruikers hun perfecte match vinden op gebied van musea, maar ook een buddy vinden om samen naar dat musea toe te gaan.

Winkel matchen:
Op deze site kunnen gebruikers op gebied van kleding stijl hun beste winkel matches vinden en andere gebruikers met dezelfde stijl om zo samen een leuk dagje winkelen te plannen.

## Job story's

### De oudere gebruiker
Deze gebruiker is wat ouder en zoekt een huisdier die niet te druk is en al wat ouder, hij vind het niet erg om wat meer tijd in het huisdier te steken aangezien hij er genoeg tijd voor heeft. Hij wil dit gemakkelijk kunnen uitzoeken, omdat ze technisch niet zo goed zijn. Zodat hij een leuk huisdier kan vinden die goed bij hem past en waarvan hij weet wat het huisdier nodig heeft van hem.

### De liefhebbende gebruiker
Deze gebruiker vind veel huisdieren leuk en wilt ze graag op 1 plek terug kunnen vinden. Want op deze manier kan hij snel zijn favoriete huisdieren terug vinden en zien of deze nog beschikbaar zijn voor adoptie.

### De gebruikers met gezinnen
Deze gebruikers zijn opzoek naar een huisdier dat past bij hun drukke gezin en willen een makkelijke manier om een huisdier te kunnen filteren op gezinsvriendelijkheid, leeftijd (het liefst jong, zodat hij mee kan groeien met de familie) en activiteit. Zo hopen zij de perfecte uitbreiding te vinden voor het gezin.

### De gebruiker die wat wilt delen
Deze gebruiker heeft net een nieuw nestje met kittens gekregen, en wilt zorgen dat zij een thuis krijgen door dit op een gemakkelijke manier te kunnen delen met eigenschappen foto's etc. Zo hoopt deze gebruiker dat andere gebruikers deze kittens een veilig huisje kunnen vinden.

## Wire frames (Detail pagina)
Op deze pagina kan de bezoeker uiteindelijk meer informatie krijgen over het dier, om zo te kunnen zien of het dier wel echt geschikt is voor hun. Dit is in verschillende stijlen uitgewerkt te zien op de gezamenlijke figma pagina. 

## Styling
We willen een vrolijke en zachte uitstraling gaan geven aan onze matching site, omdat we dit toepasselijk vinden voor het adopteren van huisdieren. 

### Naam en visie
* Naam: PetMatch of PetLink
* Slogan: “find your purr-fect match with pet match!”
* Visie: “Discover your ideal pet companion through our tailored matching algorithm that considers your lifestyle and preferences.”
* Misie: “At PetMatch, we simplify pet adoption by connecting you with your ideal furry friend through a smart, personalized platform. Together, we create joyful, lasting relationships while giving shelter animals the loving homes they deserve.”

### Kleuren en vormgeving
Kleuren:
* Paars/ Blauw: #90A5EC
* Oranje: #F47429
* Zwart: #645D5D
* Wit: #EAEAEA

Vormgeving:
Ronde vormen voor een zachtere uitstraling. Simpel en strak om de dieren nar voren te laten komen en gebruik maken van dierlijke elementen. Ook simpel en strak om bij onze volwassene doelgroep aan te sluiten.

## Detail page
### De api aanroepen
Om de detail pagina voor 1 dier te krijgen maak ik gebruik van het aanroepen van :id in mijn code's dit roept dan bij de vieuw het specifieken dier aan. Om dit werkende te krijgen via de browse moet dit met `<a href="/detail/<%= pet.id %>"></a>` inplaats van id, omdat dit anders letterlijk linkt naar een lege pagina inplaats van het aan geklikte dier. Ik liep hier in vast, maar heb dus uiteindelijk dit als de oplossing gevonden in wat ik fout deed.

### De styling
Ik vond het belangrijk om de trait list op basis van de filters boven in te zetten, omdat gebruikers dan de basis traits van de dieren kunnen zien. Ook leek het mij handig om hierbij door te linken naar soort gelijken dieren met deze filters, maar dat wil ik nog verder gaan onderzoeken. 

### Waarin ik vast liep
Elk dier heeft een omschrijving maar hier van krijg ik een minimale omschrijving van ongeveer 100 leestekens. Hierdoor wordt de tekst af gekapt alsof het een klein voorproef tekstje is. Dit wil ik uiteraard liever niet want het is onderdeel van een detail pagina, een pagina waar de gebruiker juist alle beschikbare informatie over het dier zou moeten kunnen vinden. 

## Fave page
Voor de favoriete pagina willen we gebruik maken van de search filter functie, omdat dit in onze browse pagina dit door te veel moet zoeken en bij de favorieten wordt dit op een kleinere schaal gedaan. Hieraan heb ik gewerkt eerst met de Basis en daarna met de API.

### Basis
Voor de basis heb ik eerst zelf een paar verzonnen dieren neer gezet om te kijken of ik de search functie kon laten werken zonder gekke dingen en foutmeldingen. Dit ging heel goed aangezien het ook eigenlijk maar 2 regels coden is waarin je gebruik maakt van een array die kijkt naar de kenmerken waar je op kan zoeken. Voor mijn voorbeeld heb ik naam gedaan en type dier, zoals bijvoorbeeld hond.

### Met de API
Omdat het in de favoriete pagina komt is het meer dan alleen de API waar het aan vast moet komen te zitten het moet ook linken aan de gebruiker en zijn gekozen favoriete. Met een beetje hulp van ChatGPT begreep ik hoe ik dit kon doen en dat er 2 manieren voor waren. De beste manier voor ons was de wat uitgebreidere manier, omdat dit dan niet in conflict komt met de andere functies die gebruik maken van de API.

## Like function
### De basics
Op onze website maken we veel gebruik van een like functie. Hier heb ik doormiddel van CSS en JS een animatie aan toegevoegd. De animatie werkt doormiddel van 1 afbeelding met 28 delen waar doormiddel met CSS er door heen gescrold wordt. In de JavaScript heb ik er voor gezorgd dat doormiddel van een click hij actief gaat werken. Dit moet uiteraard ook worden gelinkt aan het toevoegen van de favoriete pagina. Om dit te laten werken heb ik een Try catch functie toegevoegd in mijn JS.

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

## feedback
### feedback sessie 1
hou je ontwerp consistent en zorg dat kleuren goed zichtbaar zijn pas dit zo nodig aan.

### feedback sessie 2
Zorg dat jullie weten wat belangrijk is en doe dit eerst voor jullie allemaal extra's gaan toepassen.

### feedback sessie 3
Ons eerste feedback was dat onze buttons op de account pagina niet duidelijk naar voren kwamen dit maakte de gebruikers ervaring minder prettig.

Onze tweede feedback was dat het zoek profiel onderdeel gebruikers vriendelijker moest, omdat deze op het moment gewoon te lang is en er geen bevestiging button aanwezig was. Als tip kregen wij hier voor om het te houden bij ongeveer 5 vragen en het toevoegen van een bevestig mijn keuze bij elke vraag. Zo is ook de pagina waar je al je keuzes kan aanpassen overbodig en levert het een prettigere ervaring.
