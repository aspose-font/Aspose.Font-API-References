---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font für Node.js via C++"
description: "Rufe Informationen (Metadaten) aus einer Schriftdatei ab."
type: docs
url: /de/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_Erhalte die Glyphenanzahl der Schriftart._

```js
function AsposeFontGetGlyphCount(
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
|  | glyphCount | Anzahl der Glyphen |

### Beispiele

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
