---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font für Node.js via C++"
description: "Rufe Informationen (Metadaten) aus einer Schriftdatei ab."
type: docs
url: /de/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Erhalte die Glyphenanzahl der Schriftart._

```js
function AsposeFontGetMetrics(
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
|  | Metriken | JSON-Objekt |
| * Aufstieg |
| * Abstieg |
| * Zeilenabstand |
| * maximale Vorschubbreite |
| * minimaler linker Seitenrandabstand |
| * minimaler rechter Seitenrandabstand |
| * xMaxAusdehnung |

### Beispiele

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

