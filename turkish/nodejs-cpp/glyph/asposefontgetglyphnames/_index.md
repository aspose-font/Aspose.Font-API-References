---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Bir Yazı Tipi dosyasından bilgi (metadata) al."
type: docs
url: /tr/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_Yazı tipinin glif adlarını al._

```js
function AsposeFontGetGlyphNames(
    fileBlob,
    fileName
)
```

| Parametre | Tür | Açıklama |
| --------- | ---- | ----------- |
| fileBlob | Blob nesnesi | Dönüştürme için kaynak yazı tipinin içeriği. |
| fileName | string | Dosya adı. |

### Dönüş Değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
|  | errorCode | kod hatası (0 hata yok) |
|  | errorText | metin hatası ("" hata yok) |
|  | glyphNames | glif adları |

### Örnekler

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
