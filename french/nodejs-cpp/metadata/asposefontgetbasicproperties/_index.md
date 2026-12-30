---
title: "AsposeFontGetBasicProperties"
second_title: "Aspose.Font pour JavaScript via C++"
description: "Renvoie les propriétés de base de la police : nom de famille, style et type de police."
type: docs
url: /fr/nodejs-cpp/metadata/asposefontgetbasicproperties/
---
## AsposeFontGetBasicProperties function

_Renvoie les propriétés de base de la police : nom de famille, style et type de police._

```js
function AsposeFontGetBasicProperties(
    fileBlob,
    fileName
)
```

| Paramètre | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | objet Blob | Contenu de la police source pour la conversion. |
| fileName | string | Nom de fichier. |

### Valeur de retour

objet JSON
| Champ | Description |
| ----- | ----------- |
|  | errorCode | code d'erreur (0 aucune erreur) |
|  | errorText | texte d'erreur ("" aucune erreur) |
|  | familyName | Nom de famille de la police |
|  | style | Style de police |
|  | fontType | Type de police |

### Exemples

```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    //AsposeFontGetBasicProperties - Returns basic font properties: family name, style, and font type.
    const json = AsposeFontModule.AsposeFontGetBasicProperties(font_file);
    console.log("AsposeFontGetBasicProperties => %O",  json.errorCode == 0 ? "Family name : "  + json.familyName + "; Style: " + json.style + "; Font type: " + json.fontType : json.errorText);

});
```
**ECMAScript\ES6 js modules:**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

//AsposeFontGetBasicProperties - Returns basic font properties: family name, style, and font type.
json = AsposeFontModule.AsposeFontGetBasicProperties(font_file);
console.log("AsposeFontGetBasicProperties => %O",  json.errorCode == 0 ? "Family name : "  + json.familyName + "; Style: " + json.style + "; Font type: " + json.fontType : json.errorText);
```
