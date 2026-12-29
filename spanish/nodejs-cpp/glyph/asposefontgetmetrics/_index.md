---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font para Node.js vía C++"
description: "Obtener información (metadatos) de un archivo de fuente."
type: docs
url: /es/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Obtener recuento de glifos de la fuente._

```js
function AsposeFontGetMetrics(
    fileBlob,
    fileName
)
```

| Parámetro | Tipo | Descripción |
| --------- | ---- | ----------- |
| fileBlob | Objeto Blob | Contenido de la fuente de origen para convertir. |
| fileName | string | Nombre de archivo. |

### Valor devuelto

Objeto JSON
| Campo | Descripción |
| ----- | ----------- |
|  | errorCode | código de error (0 sin error) |
|  | errorText | texto de error ("" sin error) |
|  | métricas | Objeto JSON |
| * ascenso |
| * descenso |
| * espacio entre líneas |
| * ancho de avance máximo |
| * margen izquierdo mínimo |
| * margen derecho mínimo |
| * extensión X máxima |

### Ejemplos

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

