---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font för Node.js via C++"
description: "Hämta information (metadata) från en Font-file."
type: docs
url: /sv/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_Hämta glyfnamn för font._

```js
function AsposeFontGetGlyphNames(
    fileBlob,
    fileName
)
```

| Parameter | Typ | Beskrivning |
| --------- | ---- | ----------- |
| fileBlob | Blob-objekt | Innehåll av källfont för konvertering. |
| fileName | string | Filnamn. |

### Returvärde

JSON-objekt
| Fält | Beskrivning |
| ----- | ----------- |
|  | errorCode | felkod (0 ingen fel) |
|  | errorText | feltext ("" ingen fel) |
|  | glyfnamn | namn på glyfer |

### Exempel

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
