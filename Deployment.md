## Onderzoek naar deployment methods



## Welke deployment method ik ga gebruiken

De deployment methode die ik ga gebruiken is Git. Deze methode wordt al vanaf het begin van het project aangeraden en daar werken ook de meeste mensen mee. Ik zou niet zo goed weten waarom ik zou moeten overstappen naar een andere methode. Alles wat ik namelijk nodig heb zit in Git. Het heeft een goede documentatie, ook voor errors. En daarnaast is het simpel te gebruiken, ook het opzetten van Git met GitHub.

## Errors die ik ben tegengekomen

Tot nu toe heb ik één probleem tijdens het deployen ervaren: "You have divergent branches and need to specify how to reconcile them". Het betekende dat ik changes op mijn remote branch had maar nog niet lokaal. Ik heb dit opgelost door de volgende command lines in te typen: git config pull.rebase true # rebase en daarna git pull. Op deze manier kon ik weer committen naar Github. De oplossing had ik van [dit](https://rakeshjain-devops.medium.com/fix-to-tip-of-your-current-branch-is-behind-its-remote-counterpart-git-error-eb75f719c2d5) artikel gehaald.
