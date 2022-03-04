Iedere developer heeft z'n eigen _programmerstijl_. En dat slaat helemaal nergens op; want iedereen weet dat een beschaafd mens zijn code afsluit met een puntkomma.🙄 Om dat probleem op te lossen zijn er _linters_ uitgevonden. Een linter checkt de code van je collega's op patronen die jouw niet zinnen en verbeterd deze. Maar naast politieagentje spelen zijn ze er ook - stiekem is dit het belangrijkst - om vroegtijdig bugs en foutjes te detecteren in je code. Voor als je te lui bent om [TypeScript](https://www.typescriptlang.org/) te gebruiken. 

Maar nu blijkt dus dat je niet alleen je JavaScript stijl kunt forceren op je collega's! Er zijn dus ook CSS-linters, en HTML-linters. Ik ga me in dit wiki-artikel alleen focussen op Javascript linters omdat het gros van blok tech bestaat uit Javascript. 

## Meest Populaire Javascript Linters
Volgens [deze collectie van GitHub](https://github.com/collections/clean-code-linters) zijn er een aantal populaire linters beschikbaar:
- [ESLint](https://github.com/eslint/eslint)
- [Standard](https://github.com/standard/standard)
- [JSHint](https://github.com/jshint/jshint)

Interessant, want ik had eigenlijk alleen gehoord van ESLint door mijn stage. Terwijl Standard de meeste sterren verzameld heeft. 

## Het grote verschil
Het onderscheid wordt gemaakt in de _configuratie_ van de linters. Die heeft Standard namelijk niet, in tegenstelling tot JSHint én ESLint. Dus voor standard is het plug-and-play. Mooi voor als je weinig verstand hebt van Linters zoals ik. Maar ik wil er toch graag meer over leren, dus valt standard eigenlijk af voor dit onderzoek. 

Maar dan blijven er dus twee over: ESLint en JSLint. Zoals de naam doet vermoeden, zit er vrij weinig verschil in de twee. Ze doen allebei vrijwel hetzelfde met als uitzondering dat ESLint iets bredere ondersteuning kent en een plugin-like configuratie. Elke regel is namelijk een plugin. Vrij handig lijkt mij. Daarnaast is ESLint ook een stuk populairder. Dus ik ga voor ESLint.

## ESLint
Het begint allemaal met het ESLint configuratiebestand. Die je na het installeren van ESLint kunt initialiseren met `npm init @eslint/config`.  Je wordt vervolgens geconfronteerd met een aantal configuratie-opties. Ik ga voor: _syntax, find problems, and enforce code style_. Vervolgens wordt gevraagd welk type modules mijn project gebruikt. Aangezien ik `require()` gebruik ga ik voor CommonJS. De code moet zowel in de browser als in node draaien en ik ga - voor nu - voor een populaire style guide. En laat die van standard er tussen staan. Dus uiteraard gaan we voor die. 

In de _root_ van mijn project staat nu een nieuw bestandje: `.eslintrc.js` waarin een aantal configuratie opties staan:
```js
module.exports = {
  env: {
    browser: true,
    commonjs: true,
    es2021: true,
    node: true
  },
  extends: [
    'standard'
  ],
  parserOptions: {
    ecmaVersion: 'latest'
  },
  rules: {
  }
}
```
Nu wordt het leuk, want in de rules sectie kun je je eigen regeltjes plaatsen. Bijvoorbeeld dat je collega's gewoon die puntkomma gaan neerzetten. Want dat is beschaafd, weet je nog?
```js
module.exports = {
  env: {
    browser: true,
    commonjs: true,
    es2021: true,
    node: true
  },
  extends: [
    'standard'
  ],
  parserOptions: {
    ecmaVersion: 'latest'
  },
  rules: {
    "semi": ["error", "always"]
  }
}
```
Nu kunnen we `npx eslint serve.js` gebruiken om een bestand te linten! En ik krijg gelijk **62 errors**. Oeps. En dat klopt wel, want ik blijk heel inconsistent te zijn in het gebruik van duble quotes en single quotes. 

Na het oplossen van die single quotes blijf ik nog achter met zo'n 50 andere errors. En ik moet de hele tijd `npx eslint serve.js` intypen in m'n terminal. Vervelend, maar gelukkig heb ik net extensies onderzocht voor m'n IDE. En heeft mijne [automatische ESLint detectie](https://www.jetbrains.com/help/webstorm/eslint.html). En wordt ik met mijn eigen falen geconfronteerd:

![Schermafbeelding 2022-03-04 om 23 27 08](https://user-images.githubusercontent.com/2219074/156850299-a94e3cf8-4658-4364-8e9f-2852203dc432.png)
 
Gelukkig kan ik nu het hele bestand in één keer fixen:

![Schermafbeelding 2022-03-04 om 23 32 41](https://user-images.githubusercontent.com/2219074/156850893-0d0f975b-b0f3-42f3-a9dc-f1bd85dd93c6.png)

En inderdaad, geen enkele error meer:

![Schermafbeelding 2022-03-04 om 23 29 57](https://user-images.githubusercontent.com/2219074/156850614-78327e64-25b6-425e-834e-1bd0cf8517cc.png)

## Formatters
Prettier