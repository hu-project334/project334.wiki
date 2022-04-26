# Github gebruik

Dit document dient als leidraad voor het gebruik van git. Het doel van dit document is dat iedereen om dezelfde wijze werkt om zo bugs en merge conflicts tegen te gaan. 

Dit project maakt gebruik van een Github Feature Branch Workflow, in dit document gaan we hier basaal overheen mocht je meer in-depth informatie willen is dat [hier](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) te vinden. 

## Hoe werken feature branches
Het idee achter feature branches is dat het ontwikkelen van elke feature gebeurd in zijn eigen branch. Pas wanneer je deze feature af hebt push je deze naar de main. Het idee hierachter is zo dat de main altijd stabiel is. Op deze manier heeft elke ontwikkelaar zijn eigen branch waar hij op kan werken zonder dat er steeds merges plaats moeten vinden. Je merged pas je branch als je klaar bent met jouw feature.

## Github commands

Stage je veranderingen:

`git add <filename>`

Voeg alle staged changes toe aan een commit:

`git commit -m <bericht>`

Push je commit naar de branch waar je nu op werkt:

`git push`

Verander de branch waarop je aan het werken bent:

`git checkout <branch name>`

Als je een nieuwe branch wilt maken:

`git checkout -b <branch name>`

Kijk of er commits zijn die je nog moet pushen of moet fetchen:

`git status`

Als je alle changes nu tijdelijk wilt opslaan maar niet wil pushen:

`git stash`

Bekijk de stashes:

`git stash list`

Bekijk wat de laatste stash doet:

`git stash show`

Krijg de changes uit de laatste stash terug:

`git stash pop`

## Wanneer je merged

Wanneer je klaar bent met je feature is het tijd om te gaan mergen. De makkelijkste manier is om dit te doen met behulp van visual studio code en github zelf. Github Desktop werkt waarschijnlijk ook maar gaan we hier nu niet op in.

Het eerste wat we doen is al je changes naar je huidige branch pushen. Wanneer je dit gedaan hebt ga je de main branch nu in je feature branch pullen. Zie de screenshot hieronder:

![image](https://user-images.githubusercontent.com/104146858/165325297-2c9be2e8-c69f-43bd-8291-f82180347939.png)

Wanneer er merge conflicts optreden kan je deze gemakkelijk bekijken in de source control van visual studio code:

![image](https://user-images.githubusercontent.com/104146858/165325646-ec98158c-c648-4535-9d95-ec732cb9304a.png)

Wanneer je op een bestand met merge conflicts klikt krijg je te zien waarom het conflict is opgetreden en welke versie in welke branch staat:

![image](https://user-images.githubusercontent.com/104146858/165325793-6e9f3ea1-0881-4d09-b140-63dfde6ad430.png)

Nu heb je de optie om de changes op jouw branch (HEAD) of de binnenkomende branch (MAIN) te behouden. 

Wanneer je dit voor alle bestanden hebt gedaan is het belangrijk om te testen of alles nog werkt wanneer je dit hebt gedaan kan je een pull request openen op github en hem via de website mergen.

Wanneer een merge niet goed gaat kan je deze altijd stoppen door het volgende commando uit te voeren:

`git reset --hard HEAD`

Je branch word nu teruggezet naar de laatste commit die je hebt gedaan.
