## Server-side en client-side

Bij de client-side wil ik ervoor zorgen dat de applicatie op elke browser / device toegankelijk is. Dus dat elke gebruiker, ongeacht welke browser of functionaliteiten hij/zij over beschikt, dezelfde basis functionaliteiten hebben. Als het om de server-side gaat, wil ik voornamelijk letten op de performance van de applicatie, zodat deze op elk device goed werkt.

### Wat gebeurt er als JavaScript wordt uitgeschakeld? Worden die functies overgenomen door HTML & CSS?

Bij mijn functie (profiel aanmaken / bewerken) is het gebruik van JavaScript erg handig. Dit omdat ik veel aan de slag ga met input fields. Ik heb in een artikel gelezen dat input fields wel werken zonder JavaScript alleen dat de gebruiker moet wachten op een response vanuit de server. Met JavaScript kan je aan de gebruiker al laten weten of de ingevulde data correct is, dit zal dan wegvallen. 

Zoals ik al hierboven al had beschreven, kunnen input fields inderdaad zonder JavaScript werken alleen zal er geen validatie zijn waardoor de response heel laat is. Dit omdat input fields via de server werken, de gegevens worden opgeslagen en verwerkt en worden vervolgens doorgestuurd. Zonder JavaScript duurt het veel langer voordat het resultaat bij de gebruiker terecht komt. Tijdens de les heb ik hier meer onderzoek naar gedaan en het met de docent erover gehad. Eventuele oplossingen voor als JavaScript weg zou vallen zijn: met CSS valideren dat iets is ingevuld of niet met de :valid / :invalid properties en met attributes aangeven waar een antwoord aan moet voldoen of dat verplicht ingevuld moet worden of niet. Daarnaast kan je bijvoorbeeld met de "pattern" attribute aangeven welke tekens alleen in het veld gebruikt mogen worden of met de "min-lenght" aan hoeveel tekens een veld  moet voldoen (Developer Mozilla, 2023).

### API's om de gebruikservaring te verbeteren

Als de API's noodzakelijk zijn voor mijn applicatie, dan zal ik ze alleen gebruiken als ze compatible zijn met elke browser. API's die niet noodzakelijk zijn, maar wel de user experience verbeteren voor de devices die dat aan kunnen, wil ik ook gaan gebruiken.

## Bronnenlijst

1. Developer Mozilla. (2023, 12 maart). Client-side form validation - Learn web development | MDN. Geraadpleegd op 9 maart 2023, van https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation