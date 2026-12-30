---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font per Node.js via C++"
description: "Ottieni informazioni (metadati) da un file di font."
type: docs
url: /it/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Ottieni il conteggio dei glifi del font._

```js
function AsposeFontGetMetrics(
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
|  | metriche | Oggetto JSON |
| * ascesa |
| * discesa |
| * intervalloLinea |
| * larghezzaAvanzamentoMassima |
| * minimoPortanteLateraleSinistro |
| * minimoPortanteLateraleDestro |
| * estensioneMassimaX |

### Esempi

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

