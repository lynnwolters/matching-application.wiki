## Onderzoek naar de beste linter

Allereerst ben ik gaan kijken welke linters het populairst waren in de dev wereld. Ik kreeg verschillende linters te zien maar ook voor verschillende talen. Aan de hand van de taal waar ik in type heb ik gekozen voor het vergelijken van de twee grootste JavaScript linters: ESLint vs JSHint. Volgens Led (2018), die uitgebreid onderzoek heeft gedaan naar het verschil tussen deze twee linters, is ESLint ten opzichte van JSHint meer flexibel, customizable en uitgebreider. Bij ESlint heb je namelijk dat je meer build in regels kunt toepassen waardoor je je eigen stijl toe kan passen. Dit was voor mij al een groot voordeel omdat ik erg van structuur hou en die op mijn eigen manier wil typen. Daarnaast heeft ESLint een duidelijker error messaging tool door bijvoorbeeld precies te zeggen op welke regel de error zit, ook dat was voor mij een groot voordeel. Daarnaast stond er in het artikel dat HSLint soms verwarrend kan zijn. Al met al ben ik voor ESLint gegaan omdat ik die meer bij mij vond passen.

## Onderzoek naar formatters

In het begin gebruikte ik altijd Beautify, maar omdat de ontwikkeling daarvan is gestopt, ben ik Prettier gaan gebruiken. Deze formatter gebruik ik voor HTMl en CSS. Het is super handig omdat binnen no-time de code goed staat wat betreft indenting en regels. Ik heb gekeken naar andere populaire formatters maar veel deden hetzelfde als Prettier alleen dan voor één specifieke taal, daarom blijf ik Prettier gewoon gebruiken.

## Configuratie van de linters en formatters

Ik heb ESLint via npm run script geïnstalleerd en Prettier via een extensie in VSC. ESLint heb ik via npm geïnstalleerd zodat ik meer regels kon instellen en het helemaal zelf kon customizen. Daarnaast blijft de consistentie hetzelfde van de code als we straks met meerdere mensen gaan werken omdat ze mijn ingestelde regels moeten gebruiken doordat we dezelfde versie van ESLint gebruiken. 

Ik heb ESLint op een bepaalde manier geconfigureerd. Mijn doel was om zo dicht mogelijk bij ES6 te blijven omdat dit een vereiste is van het project. Ik heb bijvoorbeeld de regel dat ';' niet meer nodig is en dat ik alle strings met enkele aanhalingstekens type i.p.v. dubbele aanhalingstekens.

## Bronnenlijst

1. Led, S. (2018, 17 september). From JSHint to ESLint. Medium. Geraadpleegd op 8 maart 2023, van https://medium.com/@sheldonled/from-jshint-to-eslint-8a0a135fa2bf