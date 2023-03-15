## Onderzoek naar deployment services

Een deployment service is een plan / richtlijn voor het implementeren van de code. Het kan worden gebruikt om de code te bouwen, testen, integreren of produceren. Bij een deployment service zit vaak een GUI, deze laat op een simpele manier zien wat er met de code gebeurd. Of het bijvoorbeeld is opgeslagen, welke versie het is, hoelaat het is opgeslagen, door wie etc... Verschillende deployment services zijn bijvoorbeeld GIT, Heroku, AWS en Azure. Elke service heeft zijn voor -en nadelen en zullen daarom voor iedereen anders zijn. De verschillen tussen deze services liggen met name in de functies die ze bieden of bijvoorbeeld de interface (Cooper, 2023). 


## Welke deployment service ik ga gebruiken

De deployment service die ik ga gebruiken is Git. Deze service wordt al vanaf het begin van het project aangeraden en daar werken ook de meeste mensen mee. Ik zou niet zo goed weten waarom ik zou moeten overstappen naar een andere service. Alles wat ik namelijk nodig heb zit in Git. Het heeft een goede documentatie, ook voor errors. En daarnaast is het simpel te gebruiken, ook het opzetten van Git met GitHub.

## Errors die ik ben tegengekomen

Tot nu toe heb ik één probleem tijdens het deployen ervaren: "You have divergent branches and need to specify how to reconcile them". Het betekende dat ik changes op mijn remote branch had maar nog niet lokaal. Ik heb dit opgelost door de volgende command lines in te typen: git config pull.rebase true # rebase en daarna git pull. Op deze manier kon ik weer committen naar Github. De oplossing had ik van [dit](https://rakeshjain-devops.medium.com/fix-to-tip-of-your-current-branch-is-behind-its-remote-counterpart-git-error-eb75f719c2d5) artikel gehaald.

## Bronnenlijst

1. Cooper, S. (2023, 12 januari). 9 Best Software Deployment Tools – Updated 2023. Comparitech. Geraadpleegd op 13 maart 2023, van https://www.comparitech.com/net-admin/software-deployment-tools/
