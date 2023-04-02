## Herkansing

Voor de herkansing van front-end development (A1) moest ik een API toevoegen omdat ik dat nog niet had gedaan. Deze vereiste had ik helaas over het hoofd gezien bij het beoordelingsformulier en ik moest dat alsnog toepassen zodat ik kon laten zien dat ik de skills bevat om een API toe te voegen en de progressive enhancement kon verbeteren van mijn matching applicatie. 

In mijn [API onderzoek](https://github.com/lynnwolters/matching-application/wiki/API's-onderzoek) had ik al het idee om het input field van de woonplaats zo correct mogelijk te maken door een API te gebruiken die zou checken of het een echte locatie was wat de gebruiker invulde, op deze manier kunnen er nauwelijks fouten worden gemaakt wat betreft het invullen van de woonplaats. Helaas lukte het mij niet om de gevonden API te implementeren omdat dat te lastig was en ik dacht dat het niet persé nodig was. 

Toen ik aan mijn herkansing begon en wist dat ik een API moest toevoegen heb ik eerst feedback aan de front-end development docent gevraagd. Hij kwam met het geweldige idee om de geolocation web API te gebruiken om de specifieke locatie van de gebruiker op te halen. Dit was makkelijker om te implementeren omdat hier geen API-key voor nodig was. Ik kreeg van de docent een opzetje en ik heb het vervolgens geïmplementeerd en uitgebreid in mijn eigen matching applicatie zodat het een handige functie werd. 

De functie gaat als volgt: de web API haalt de latitude en longitude van de gebruiker op waardoor de locatie wordt bepaald, deze wordt vervolgens op een map laten zien en in het input field komt de woonplaats te staan a.h.v. waar het punt zich bevindt. Als je bijvoorbeeld  op reis bent en je dus niet in je woonplaats bevindt dan kan je ervoor kiezen om in het input field de woonplaats alsnog naar jouw eigen woonplaats te veranderen. Daarnaast, als de JavaScript uitvalt, dan heb komt het originele input field terug waarin je ook je woonplaats invult. Als laatste werkt de API met de database, dus de opgehaalde locatie a.h.v. de latitude en longitude wordt opgeslagen in MongoDB d.m.v. een POST request en wordt vervolgens ook op het profiel geplaatst d.m.v. een GET request.

<img width="494" alt="Scherm­afbeelding 2023-04-02 om 18 07 23" src="https://user-images.githubusercontent.com/47858242/229365783-25997db9-7409-4336-8854-2702153f47a1.png">

