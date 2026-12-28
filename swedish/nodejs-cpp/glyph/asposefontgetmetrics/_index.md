---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font för Node.js via C++"
description: "Hämta information (metadata) från en Font-file."
type: docs
url: /sv/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Hämta antalet teckenformer för typsnittet._

```js
function AsposeFontGetMetrics(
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
|  | mått | JSON-objekt |
| * höjd |
| * nedstigning |
| * radavstånd |
| * maximal framstegsbredd |
| * minsta vänstra sidbäring |
| * minsta högra sidbäring |
| * xMaxOmfång |

### Exempel

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

