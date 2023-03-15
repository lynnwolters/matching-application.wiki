## Client / server flow

De gebruiker begint met een leeg profiel. Hij / zij klikt vervolgens op de profiel bewerken knop om te beginnen. Je komt dan terecht op de Profiel Bewerken pagina waar je allerlei input velden hebt. Je vult de verplichte input velden in om door te kunnen gaan en klikt vervolgens op de save knop om de gegevens op te slaan. Je wordt daarna naar de profiel pagina gestuurd en ziet daar de ingevulde gegevens staan bij de desbetreffende vakken. Nu heb je een profiel aangemaakt. Als je dat profiel wil aanpassen klik je weer op de profiel bewerken knop en volg je dezelfde stappen.

## Wat gebeurt er met de data

De data wordt als eerst naar de database collectie in MongoDB gestuurd zodra je op de save knop drukt. Dit gebeurt d.m.v. een HTTP POST methode. Vervolgens wordt deze data in bijhorende objecten gestopt met de naam 'profile', dat is de user profile die telkens wordt aangemaakt bij het submitten van het formulier. Daarna wordt het profiel met de HTTP GET methode ingelezen en opgehaald. Met het ophalen van deze data worden de objecten gekoppeld aan EJS templates. De data wordt ingevuld in de bijhorende EJS templates. Bijvoorbeeld je voornaam wordt in de EJS template 'firstName' gezet. Op deze manier krijg je de ingevulde gegevens terug te zien op je profiel.

<img width="916" alt="Scherm­afbeelding 2023-03-15 om 20 37 09" src="https://user-images.githubusercontent.com/47858242/225426724-48677301-52a1-4819-82b5-2cb39d9c2ee2.png">

## Hoe worden de routes gestructureerd?

Alle routes probeer ik op dezelfde manier te structureren, variablen bovenaan, render elementen eronder etc... Daarnaast heb ik eerst de routes van de index.ejs pagina neergezet en daaronder de routes voor de profiel-bewerken.ejs pagina. Dit omdat de index.ejs als eerst moet worden ingeladen.

<img width="913" alt="Scherm­afbeelding 2023-03-15 om 20 51 08" src="https://user-images.githubusercontent.com/47858242/225426651-4779675f-437f-4c69-bdb3-48d3b29a1b56.png">
