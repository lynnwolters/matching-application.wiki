## Progressive enhancement vragen

### Wat gebeurt eraan de server-side en wat aan de client-side?

Bij de client-side wil ik zorgen dat de applicatie op elke browser / device responsive en toegankelijk is. Als het om de server-side gaat, wil ik voornamelijk letten op de performance van de applicatie, zodat deze op elk device goed werkt.

### Ga je web API's gebruiken aan de client-side om de gebruikerservaring te verbeteren?

Als de API's noodzakelijk zijn voor mijn applicatie, dan zal ik ze alleen gebruiken als ze compatible zijn met elke browser. API's die niet noodzakelijk zijn, maar wel de user experience verbeteren voor de devices die dat aan kunnen, wil ik ook gaan gebruiken.

### Wat gebeurt er als JavaScript wordt uitgeschakeld? Worden die functies overgenomen door HTML & CSS?

Bij mijn functie (profiel aanmaken / bewerken) is het gebruik van JavaScript erg handig. Dit omdat ik veel aan de slag ga met input fields. Ik heb in een artikel gelezen dat input fields wel werken zonder JavaScript alleen dat de gebruiker moet wachten op een response vanuit de server. Met JavaScript kan je aan de gebruiker al laten weten of de ingevulde data correct is, dit zal dan wegvallen.

## Progressive enhancement tijdens de les besproken 

Zoals ik al hierboven al had beschreven, kunnen input fields inderdaad zonder JavaScript werken alleen zal er geen validatie zijn waardoor de response heel laat is. Dit omdat input fields via de server werken, de gegevens worden opgeslagen en verwerkt en worden vervolgens doorgestuurd. Zonder JavaScript duurt het veel langer voordat het resultaat bij de gebruiker terecht komt. Tijdens de les heb ik hier meer onderzoek naar gedaan en het met de docent erover gehad. Eventuele oplossingen voor als JavaScript weg zou vallen zijn: met CSS valideren dat iets is ingevuld of niet en met attributes aangeven waar een antwoord aan moet voldoen in een input field. Zoals uit hoeveel letters de achternaam moet bestaan en dat leeftijd een getal moet zijn.