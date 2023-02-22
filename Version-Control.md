## Mijn commit plan

### Do you use different branches for different features?
Tot nu toe nog niet maar naarmate de code complexer wordt wil ik dat wel gaan gebruiken.

### How do you write your commit messages?
Mijn commit strategie was eerst op een zo concreet mogelijke manier uitleggen wat er veranderd is. Na het lezen van [dit](https://cbea.ms/git-commit/) artikel, ben ik mijn strategie aan gaan passen omdat de andere te onduidelijk was. Mijn nieuwe commit plan gaat als volgt:

* Naam, datum / tijd en versie van commit bovenaan
* Een titel toevoegen van ongeveer 50 karakters in hoofdletters
* Een opsomming geven van wat er veranderd is en waarom 

### When do you commit?
Als ik een 'groot deel' heb geprogrammeerd wat gemiddeld 3 keer op een dag is. Met een 'groot deel' bedoel ik een feature of sectie die ik af heb, bijvoorbeeld iets responsive hebben gemaakt of een feature heb gebouwd die werkt. Kleinere commits komen ook voor, dit als ik in de tussentijd iets moet aanpassen of als ik moet stoppen. 

### Do you use the commandline and what commands do you typically use?
Ja, eigenlijk de hele tijd. Ik gebruiker het meest git add ., git commit -m '' en git push. Daarnaast gebruik ik als ik begin met programmeren git pull zodat mijn project up to date is.

### Do you use a GUI or the version control build into your code editor?
Nee ik wil alles via de terminal doen om twee redenen: zodat ik weet hoe het werkt en het blijf onthouden + dat ik het een leukere variant vind, ik voel mij altijd een hacker als ik commit ;). 

### Did you encouter any problems while setting up GitHub?
Ben ik nog niet tegengekomen.

### Are you using SSH or personal access token?
/ 

### Did you have any merge conflicts or problems when merging?
Tot nu toe heb ik één probleem tijdens het mergen ervaren: "You have divergent branches and need to specify how to reconcile them". Het betekende dat ik changes op mijn remote branch had maar nog niet locaal. Ik heb dit opgelost door de volgende command lines in te typen: git config pull.rebase true # rebase en daarna git pull. Op deze manier kon ik weer committen naar Github. De oplossing had ik van [dit](https://rakeshjain-devops.medium.com/fix-to-tip-of-your-current-branch-is-behind-its-remote-counterpart-git-error-eb75f719c2d5) artikel gehaald.