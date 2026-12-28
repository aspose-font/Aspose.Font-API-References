---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font för Node.js via C++"
description: "Hämta information (metadata) från en Font-file."
type: docs
url: /sv/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_Hämta antalet teckenformer för typsnittet._

```js
function AsposeFontGetGlyphCount(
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
|  | glyphCount | antal teckenformer |

### Exempel

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
