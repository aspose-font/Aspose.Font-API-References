---
title: "AsposeFontConvert"
second_title: "Aspose.Font pour Node.js via C++"
description: "Convertit la police en un autre format"
type: docs
weight: 10
url: /fr/nodejs-cpp/convert/asposefontconvert/
---
## AsposeFontConvert function

Convertit la police en un autre format.

```js
function AsposeFontConvert(
    fileName,
    fontType,
    fontSavingFormat
)
```

| Paramètre | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Nom de fichier. |
| fontType | FontType | Type de police à convertir. |
| fontSavingFormat | FontSavingFormats | Format de police dans lequel convertir. |

### Valeur de retour

objet JSON
| Champ | Description |
| ----- | ----------- |
|  | errorCode | code d'erreur (0 aucune erreur) |
|  | errorText | texte d'erreur ("" aucune erreur) |
|  | fileNameResult | nom de fichier résultat |

### Remarques

Remarque: le type de police TTF n’est désormais pris en charge que.

### Exemples

**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log('Aspose.Font for Node.js via C++ example');

AsposeFont().then(AsposeFontModule => {
    //call AsposeFontConvert to convert font
    const json = AsposeFontModule.AsposeFontConvert(font_file,AsposeFontModule.FontType.TTF,AsposeFontModule.FontSavingFormats.WOFF);
    console.log("AsposeFontConvert : %O",  json.errorCode == 0 ? font_file + ' => ' + json.fileNameResult : json.errorText);
});
```
**ECMAScript\ES6 js modules**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

const json = AsposeFontModule.AsposeFontConvert(font_file,AsposeFontModule.FontType.TTF,AsposeFontModule.FontSavingFormats.WOFF);
console.log("AsposeFontConvert => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
```

### Voir aussi

* enum [FontType](../../enumerations/fonttype/)
* enum [FontSavingFormats](../../enumerations/fontsavingformats/)
