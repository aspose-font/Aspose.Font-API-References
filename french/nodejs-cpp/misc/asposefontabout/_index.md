---
title: "AsposeFontAbout"
second_title: "Aspose.Font pour Node.js via C++"
description: "Obtenir des informations sur le produit."
type: docs
url: /fr/nodejs-cpp/misc/AsposeFontAbout/
---

## AsposeFontAbout function

Obtenir des informations sur le produit.

```js
function AsposeFontAbout()
```

### Valeur de retour

objet JSON
| Champ | Description |
| ----- | ----------- |
| errorCode | code d'erreur (0 aucune erreur) |
| errorText | texte d'erreur ("" aucune erreur) |
| produit | Nom du produit |
| version | Version du produit |
| islicensed | Le produit est sous licence |


## Exemple
**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    json = AsposeFontModule.AsposeFontAbout();
    console.log("AsposeFontAbout => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
});
```
**ECMAScript\ES6 js modules:**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

//AsposeFontAbout - Get info about Product
const json = AsposeFontModule.AsposeFontAbout();
console.log("AsposeFontAbout => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```
