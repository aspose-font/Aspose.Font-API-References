---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font per Node.js via C++"
description: "Ottieni informazioni (metadati) da un file di font."
type: docs
url: /it/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_Ottieni i nomi dei glifi del font._

```js
function AsposeFontGetGlyphNames(
    fileBlob,
    fileName
)
```

| Parametro | Tipo | Descrizione |
| --------- | ---- | ----------- |
| fileBlob | Oggetto Blob | Contenuto del font sorgente per la conversione. |
| fileName | string | Nome file. |

### Valore di ritorno

Oggetto JSON
| Campo | Descrizione |
| ----- | ----------- |
|  | errorCode | errore di codice (0 nessun errore) |
|  | errorText | errore di testo ("" nessun errore) |
|  | glyphNames | nomi dei glifi |

### Esempi

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
