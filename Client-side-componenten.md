## Wat voor JavaScript code gebruik je om de client-side ervaring te verbeteren? 

Ik heb met JavaScript een functie gemaakt voor de submit button van het formulier. Er zitten verschillende functies in waardoor de ervaring  beter wordt:

* De submit button wordt groen en is klikbaar als alle verplichte velden op de juiste manier zijn ingevuld
* De submit button wordt rood en is niet klikbaar als je een verplicht veld niet heb ingevuld of niet op de correcte manier
* De submit button wordt groen en klikbaar als er een bewerking wordt gedaan, hij blijft grijs en niet klikbaar als je niks aanpast omdat er geen verandering is om op te slaan

<img width="493" alt="Scherm­afbeelding 2023-03-15 om 13 45 55" src="https://user-images.githubusercontent.com/47858242/225316582-93e13802-9f56-4a62-a3b8-2a7438628490.png">

## Wat heb je met CSS uitgebreid om de client-side ervaring te verbeteren?

Ik heb de volgende functies met HTML en CSS gemaakt om de ervaring te verbeteren:

* Input velden met algemene informatie moeten verplicht worden ingevuld, dit heb ik gedaan met de 'required' attribute, daarnaast heb ik een '*' teken bij de velden gezet
* Velden waarin alleen tekst en geen speciale tekens of nummers horen zoals de voornaam en achternaam heb ik gespicficeerd d.m.v. de "pattern" attribute, hiermee kan je instellen welke tekens in een field gebruikt mogen worden of niet
* Velden die verplicht zijn heb ik extra uitleg gegeven als je erover heen hovert met de "title" attribute, deze verteld waar het input veld aan moet voldoen
* Verplichte velden hebben een rode rand als ze niet zijn ingevuld of niet op de juiste manier, dit d.m.v. de :invalid property
* Verplichte velden die op de juiste manier zijn ingevuld krijgen een groene rand d.m.v. de :valid property

<img width="485" alt="Scherm­afbeelding 2023-03-15 om 14 09 19" src="https://user-images.githubusercontent.com/47858242/225318316-802a29f8-4e0f-4659-8ee9-466f76ec5357.png">

## Wat is de fallback als JavaScript het niet meer doet?

Als JavaScript het niet meer doet, dan krijgt de client a.d.h.v. wat ik hierboven heb beschreven, feedback te zien of het goed gaat of niet. Doordat ik de velden zo specifiek mogelijk heb gemaakt kunnen er haast geen fouten gemaakt worden als het formulier verzonden wordt. Daarnaast kan je niet je niet op de submit button klikken als je de vereiste velden niet hebt ingevuld of niet correct.

<img width="485" alt="Scherm­afbeelding 2023-03-15 om 13 53 03" src="https://user-images.githubusercontent.com/47858242/225318888-bc026a11-5e5e-4c7c-abb7-ce74c0c9be14.png">

## Werken de enhancement functies in alle browsers?

Ik heb de futures in Chrome, Safari en FireFox getest, in deze veelgebruikte browsers werken de enhancement features. Daarnaast heb ik gekeken naar de website [Can I Use](https://caniuse.com/?search=%3Ainvalid). Deze website verteld precies welke HTML/CSS functies op welke browsers werken en welke versie. :valid en :invalid werken op elke browser versie die op het moment is uitgebracht. Dat geldt hetzelfde voor de required,"title" en "pattern" attributes. Ofwel, alle enhancement functies werken op elke browsers.

## Wat voor features van ES6 gebruik je?

Tijdens het schrijven van mijn code heb ik gebruik gemaakt van de volgende ES6 features:

* De let en const keywords
* Arrow functions
* Geen dubbele aanhalingstekens bij strings maar enkele
* Geen ';' teken meer bij einde van zinnen
* Template literals