---
title: "AsposeFontConvertToTTF"
second_title: "Aspose.Font pour Node.js via C++"
description: "Convertit la police au format ttf"
type: docs
weight: 10
url: /fr/nodejs-cpp/convert/asposefontconverttottf/
---
## AsposeFontConvertToTTF function

Convertit la police au format TTF.

```js
function AsposeFontConvertToTTF(
    fileName,
    fontType
)
```

| Paramètre | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Nom de fichier. |
| fontType | FontType | Type de police à convertir. |

### Valeur de retour

objet JSON
| Champ | Description |
| ----- | ----------- |
|  | errorCode | code d'erreur (0 aucune erreur) |
|  | errorText | texte d'erreur ("" aucune erreur) |
|  | fileNameResult | nom de fichier résultat |

### Exemples

**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');
const font_file = "./fonts/Lora-Regular.ttf";
console.log('Aspose.Font for Node.js via C++ example');
AsposeFont().then(AsposeFontModule => {
    //call AsposeFontConvert to convert font
    const json = AsposeFontModule.AsposeFontConvertToTTF(font_file,AsposeFontModule.FontType.TTF,AsposeFontModule.FontSavingFormats.WOFF);
    console.log("AsposeFontConvert : %O",  json.errorCode == 0 ? font_file + ' => ' + json.fileNameResult : json.errorText);
});
```
**ECMAScript/ES6 js modules**:
```js
import AsposeFont from 'asposefontnodejs';
const font_file ="./fonts/arial.ttf";
const AsposeFontModule = await AsposeFont();
console.log('Aspose.Font for Node.js via C++ example');
const json = AsposeFontModule.AsposeFontConvertToTTF(font_file,AsposeFontModule.FontType.TTF,AsposeFontModule.FontSavingFormats.WOFF);
console.log("AsposeFontConvert => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
```

### Voir aussi

* function [AsposeFontConvert](../asposefontconvert/)
* enum [FontType](../../enumerations/fonttype/)
