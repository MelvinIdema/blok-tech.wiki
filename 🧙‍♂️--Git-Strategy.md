Niet voor niets heeft deze pagina een tovenaartje 🧙‍♂️ als emoji. _Git_ kan namelijk nog wel eens aanvoelen als magie. In ieder geval voor mij. Zeker tijdens het lezen van de [Git Best Practices](https://sethrobertson.github.io/GitBestPractices) kwam ik erachter dat Git meer is dan commits, branches en repositories. _Diffing_, _stashing_, _squashing_, _tags_. Ik had werkelijk geen flauw benul. 

Uitgelezen kans dus om eens wat dieper in Git te duiken. 

## Typische Git Workflow
Een typische Git workflow bestaat uit de 4 voornaamste commando's:
```
git status
```
Laat zien welke bestanden gewijzigd, verwijderd, toegevoegd of _untracked_ zijn.
```
git add <filename>
```
Voegt bestanden toe aan de _staging_ sectie van Git om later te committen. 
```
git commit [-a] -m <short message in present tense>
```
Zet een _checkpoint_ en voegt de commit toe aan de repository. [-a] kan gebruikt worden om de add stap over te slaan.
```
git log
```
Laat alle gedane commits zien.

## Atomic Commits

Aangezien Git al meer dan 15 jaar bestaat en wij programmeurs standaarden fantastisch vinden ontkomt ook de `git commit` niet aan deze standaarddrang. 

Zo moet een commit zich focussen op maar 1 ding: Een bug, een feature of een fix. Zodat, wanneer je bijvoorbeeld terug moet naar een commit of een commit moet ongedaan maken je niet allerlei randzaken daarbij ook ongedaan maakt. 

### De tegenwoordige tijd
Daarnaast is er veel discussie over het gebruik van de tegenwoordige tijd vs de verleden tijd. `Make bar do foo` of `Made bar do foo`. Git zelf gebruikt de tegenwoordige tijd; maar er zijn ook goede argumenten voor de verleden tijd. Zoals in [dit artikel](https://medium.com/@corrodedlotus/which-tense-should-be-used-on-a-git-commit-message-121cb641134b). Waarin de auteur pleit voor het gebruik van de verleden tijd. Aangezien Git zelf de tegenwoordige tijd gebruikt ga ik die ook gebruiken.

```
Change 🧙‍♂️ Git Strategy wiki page
```

### Whoops, you've made a mistake
Door `--amend` (letterlijke vertaling: wijzigen) kun je de vorige commit wijzigen. Dit is handig bij het vergeten van een bestand of als er nog een kleine fix in je feature nodig was.

<!--

## Favorite Git Commands
In de Katacoda tutorial scenario 2 hebben we geleerd over de `git difftool` command. Dit voelt als een minimale variant van een git GUI en hier wist ik eerder nog niet van. Zeker mijn favoriete command. Ook `git revert <commit-ish>` is een fijne command aangezien je hiermee een commit kan ongedaan maken door een nieuwe commit te maken. Zo houd je de boel overzichtelijk. 

## Strategie
### Commit Early and Commit Often
Seth Robertson adviseert in zijn [Git Best Practices](https://sethrobertson.github.io/GitBestPractices) om zo vroeg mogelijk en zo vaak mogelijk te committen. Dat ga ik zeker aanhouden. 

### Backups
Verder adviseert Seth om ouderwetse backups te maken. Dit ga ik voortaan elke zondagavond doen door de git folder te kopieëren naar een lokale backups map. 

--!>