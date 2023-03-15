## Wat voor JavaScript code gebruik je om de client-side ervaring te verbeteren? 

Ik heb met JavaScript een functie gemaakt voor de submit button van het formulier. Er zitten verschillende functies in waardoor de ervaring  beter wordt:

* De submit button wordt groen als alle verplichte velden op de juiste manier zijn ingevuld
* De submit button wordt rood als je een verplicht veld niet heb ingevuld of niet op de correcte manier
* De submit button wordt groen als er een bewerking wordt gedaan, hij blijft grijs als je niks aanpast omdat er geen verandering is om op te slaan

<img width="493" alt="Scherm­afbeelding 2023-03-15 om 13 45 55" src="https://user-images.githubusercontent.com/47858242/225316582-93e13802-9f56-4a62-a3b8-2a7438628490.png">

<img width="1170" alt="Scherm­afbeelding 2023-03-15 om 13 57 12" src="https://user-images.githubusercontent.com/47858242/225315484-e013599f-6b5a-4543-b50f-4cfa4f49dcdd.png">

## Wat heb je met CSS uitgebreid om de client-side ervaring te verbeteren?

Ik heb de volgende functies met HTML en CSS gemaakt om de ervaring te verbeteren:

* Input velden met algemene informatie moeten verplicht worden ingevuld, dit heb ik gedaan met de 'required' attribute, daarnaast heb ik een '*' teken bij de velden gezet
* Velden waarin alleen tekst en geen speciale tekens of nummers horen zoals de voornaam en achternaam heb ik gespicficeerd d.m.v. de "pattern" attribute, hiermee kan je instellen welke tekens in een field gebruikt mogen worden of niet
* Velden die verplicht zijn heb ik extra uitleg gegeven als je erover heen hovert met de "title" attribute, deze verteld waar het input veld aan moet voldoen
* Verplichte velden hebben een rode rand als ze niet zijn ingevuld of niet op de juiste manier, dit d.m.v. de :invalid property
* Verplichte velden die op de juiste manier zijn ingevuld krijgen een groene rand d.m.v. de :valid property

## Wat is de fallback als JavaScript het niet meer doet?

## Werken de enhancement functies in alle browsers?

## Wat voor features van ES6 gebruik je?