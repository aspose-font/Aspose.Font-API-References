---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font pour Node.js via C++"
description: "Obtenir les informations (métadonnées) d'un fichier de police."
type: docs
url: /fr/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Obtenir le nombre de glyphes de la police._

```js
function AsposeFontGetMetrics(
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
|  | métriques | objet JSON |
| * ascension |
| * descente |
| * interligne |
| * advanceWidthMax |
| * minLeftSideBearing |
| * minRightSideBearing |
| * xMaxExtent |

### Exemples

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

