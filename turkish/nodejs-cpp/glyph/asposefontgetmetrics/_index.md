---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Bir Yazı Tipi dosyasından bilgi (metadata) al."
type: docs
url: /tr/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Yazı tipinin glif sayısını al._

```js
function AsposeFontGetMetrics(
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
|  | metrikler | JSON nesnesi |
| * yükseliş |
| * iniş |
| * satırAralığı |
| * azamiİleriGenişlik |
| * minimumSolTarafTaşıma |
| * minimumSağTarafTaşıma |
| * xMaksimumGenişlik |

### Örnekler

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

