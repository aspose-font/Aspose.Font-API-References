---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font pour Node.js via C++"
description: "Obtenir les informations (métadonnées) d'un fichier de police."
type: docs
url: /fr/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_Obtenir les noms de glyphes de la police._

```js
function AsposeFontGetGlyphNames(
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
|  | glyphNames | noms des glyphes |

### Exemples

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
