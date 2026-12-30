---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font pour Node.js via C++"
description: "Obtenir les informations (métadonnées) d'un fichier de police."
type: docs
url: /fr/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_Obtenir le nombre de glyphes de la police._

```js
function AsposeFontGetGlyphCount(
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
|  | glyphCount | nombre de glyphes |

### Exemples

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
