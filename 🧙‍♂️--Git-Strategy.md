Niet voor niets heeft deze pagina een tovenaartje 🧙‍♂️ als emoji. _Git_ kan namelijk nog wel eens aanvoelen als magie. In ieder geval voor mij. Zeker tijdens het lezen van de [Git Best Practices](https://sethrobertson.github.io/GitBestPractices) kwam ik erachter dat Git meer is dan commits, branches en repositories. _Diffing_, _stashing_, _squashing_, _tags_. Ik had werkelijk geen flauw benul. 

Uitgelezen kans dus om eens wat dieper in Git te duiken. 

## Typische Git Workflow
Een typische Git workflow bestaat uit de 4 voornaamste commando's:
```
git status
```

```
git add <filename>
```

```
git commit -m <short message in present tense>
```

```
git log
```

<!--

## Favorite Git Commands
In de Katacoda tutorial scenario 2 hebben we geleerd over de `git difftool` command. Dit voelt als een minimale variant van een git GUI en hier wist ik eerder nog niet van. Zeker mijn favoriete command. Ook `git revert <commit-ish>` is een fijne command aangezien je hiermee een commit kan ongedaan maken door een nieuwe commit te maken. Zo houd je de boel overzichtelijk. 

## Strategie
### Commit Early and Commit Often
Seth Robertson adviseert in zijn [Git Best Practices](https://sethrobertson.github.io/GitBestPractices) om zo vroeg mogelijk en zo vaak mogelijk te committen. Dat ga ik zeker aanhouden. 

### Backups
Verder adviseert Seth om ouderwetse backups te maken. Dit ga ik voortaan elke zondagavond doen door de git folder te kopieëren naar een lokale backups map. 

--!>