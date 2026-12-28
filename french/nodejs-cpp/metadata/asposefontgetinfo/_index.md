---
title: "AsposeFontGetInfo"
second_title: "Aspose.Font pour Node.js via C++"
description: "Obtenir les informations (métadonnées) d'un fichier de police."
type: docs
url: /fr/nodejs-cpp/metadata/asposefontgetinfo/
---
## AsposeFontGetInfo function

_Obtenir les informations (métadonnées) d'un fichier de police._

```js
function AsposeFontGetInfo(
    fileName
)
```

| Paramètre | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Nom de fichier. |

### Valeur de retour

objet JSON
| Champ | Description |
| ----- | ----------- |
|  | errorCode | code d'erreur (0 aucune erreur) |
|  | errorText | texte d'erreur ("" aucune erreur) |
|  | enregistrements | Tableau d'objets JSON : |
|  | * NameId | identifiant de nom |
|  | * PlatformId | identifiant de plateforme |
|  | * PlatformSpecificId | identifiant spécifique à la plateforme |
|  | * LanguageId | identifiant de langue |
|  | * Info | contenu de l'enregistrement de nom |

### Exemples

**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    //AsposeFontGetInfo - get metadata information
    const json = AsposeFontModule.AsposeFontGetInfo(font_file);
    console.log("AsposeFontGetInfo => %O",  json.errorCode == 0 ? json.records.reduce((ret, a) => ret +
        "\nNameId : " + a.NameId
        + "; PlatformId : " + a.PlatformId
        + "; PlatformSpecificId : " + a.PlatformSpecificId
        + "; LanguageId : " + a.LanguageId
        + "; Info : " + a.Info,"") : json.errorText);

});
```
**ECMAScript\ES6 js modules:**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

//AsposeFontGetInfo - get metadata font information
json = AsposeFontModule.AsposeFontGetInfo(font_file);
console.log("AsposeFontGetInfo => %O",  json.errorCode == 0 ? json.records.reduce((ret, a) => ret +
    "\nNameId : " + a.NameId
  + "; PlatformId : " + a.PlatformId
  + "; PlatformSpecificId : " + a.PlatformSpecificId
  + "; LanguageId : " + a.LanguageId
  + "; Info : " + a.Info,"") : json.errorText);
```
