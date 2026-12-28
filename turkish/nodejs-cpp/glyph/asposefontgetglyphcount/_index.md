---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Bir Yazı Tipi dosyasından bilgi (metadata) al."
type: docs
url: /tr/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_Yazı tipinin glif sayısını al._

```js
function AsposeFontGetGlyphCount(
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
|  | glyphCount | glif sayısı |

### Örnekler

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
