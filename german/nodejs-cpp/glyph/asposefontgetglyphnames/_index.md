---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font für Node.js via C++"
description: "Rufe Informationen (Metadaten) aus einer Schriftdatei ab."
type: docs
url: /de/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_Glyph-Namen der Schriftart abrufen._

```js
function AsposeFontGetGlyphNames(
    fileBlob,
    fileName
)
```

| Parameter | Typ | Beschreibung |
| --------- | ---- | ----------- |
| fileBlob | Blob-Objekt | Inhalt der Quellschriftart für die Konvertierung. |
| fileName | string | Dateiname. |

### Rückgabewert

JSON-Objekt
| Feld | Beschreibung |
| ----- | ----------- |
|  | errorCode | Fehlercode (0 kein Fehler) |
|  | errorText | Fehlertext ("" kein Fehler) |
|  | glyphNames | Namen der Glyphs |

### Beispiele

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
