---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font para Node.js vía C++"
description: "Obtener información (metadatos) de un archivo de fuente."
type: docs
url: /es/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_Obtener nombres de glifos de la fuente._

```js
function AsposeFontGetGlyphNames(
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
|  | glyphNames | nombres de glifos |

### Ejemplos

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
