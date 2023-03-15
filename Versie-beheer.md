## Mijn commit plan

### Commit messages
Mijn commit strategie was eerst op een zo concreet mogelijke manier uitleggen wat er veranderd is. Na het lezen van [dit](https://cbea.ms/git-commit/) artikel, ben ik mijn strategie aan gaan passen omdat de andere alsnog te onduidelijk en te ongestructureerd was. Mijn nieuwe commit plan is als volgt:

* Naam, datum / tijd en versie van commit bovenaan
* Een titel toevoegen van ongeveer 50 karakters in hoofdletters
* Een opsomming geven van wat er veranderd is en waarom 

Ik commit als ik een 'groot deel' heb geprogrammeerd wat gemiddeld 3 keer op een dag is. Met een 'groot deel' bedoel ik een feature of sectie die ik af heb, bijvoorbeeld iets responsive hebben gemaakt of een feature heb gebouwd die werkt. Kleinere commits komen ook voor, dit als ik in de tussentijd iets moet aanpassen of als ik moet stoppen. 

### Branches
Tijdens dit project heb ik geen gebruik gemaakt van branches. Dit omdat ik in mijn eentje werkte waardoor er minder snel conflicten komen omdat je niet met meerdere developers werkt en daarnaast ging ik pas de code committen als ik het zelf eerst uitgebreid had getest.

### Command line
Ik maak veel gebruik van de command line omdat ik mijzelf dat aan wou leren en het een leukere variant vind dan de ingebouwde commit functie in Visual Studio Code. Ik gebruiker het meest git add ., git commit -m '' en git push. Daarnaast gebruik ik als ik begin met programmeren git pull zodat mijn project up to date is en er geen conflicten ontstaan als ik het ga mergen. 

Tot nu toe heb ik één probleem tijdens het mergen ervaren: "You have divergent branches and need to specify how to reconcile them". Het betekende dat ik changes op mijn remote branch had maar nog niet lokaal. Ik heb dit opgelost door de volgende command lines in te typen: git config pull.rebase true # rebase en daarna git pull. Op deze manier kon ik weer committen naar Github. De oplossing had ik van [dit](https://rakeshjain-devops.medium.com/fix-to-tip-of-your-current-branch-is-behind-its-remote-counterpart-git-error-eb75f719c2d5) artikel gehaald.

### SSH of personal access token
Tijdens dit project heb ik geen SSH of personal access token ontvangen. Ik heb hier dus ook niet mee gewerkt.
