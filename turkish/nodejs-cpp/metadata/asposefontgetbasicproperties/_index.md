---
title: "AsposeFontGetBasicProperties"
second_title: "Aspose.Font için JavaScript üzerinden C++"
description: "Temel yazı tipi özelliklerini döndürür: aile adı, stil ve yazı tipi türü."
type: docs
url: /tr/nodejs-cpp/metadata/asposefontgetbasicproperties/
---
## AsposeFontGetBasicProperties function

_Temel yazı tipi özelliklerini döndürür: aile adı, stil ve yazı tipi türü._

```js
function AsposeFontGetBasicProperties(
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
|  | familyName | Yazı tipi aile adı |
|  | stil | Yazı tipi stili |
|  | fontType | Yazı tipi türü |

### Örnekler

```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    //AsposeFontGetBasicProperties - Returns basic font properties: family name, style, and font type.
    const json = AsposeFontModule.AsposeFontGetBasicProperties(font_file);
    console.log("AsposeFontGetBasicProperties => %O",  json.errorCode == 0 ? "Family name : "  + json.familyName + "; Style: " + json.style + "; Font type: " + json.fontType : json.errorText);

});
```
**ECMAScript\ES6 js modules:**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

//AsposeFontGetBasicProperties - Returns basic font properties: family name, style, and font type.
json = AsposeFontModule.AsposeFontGetBasicProperties(font_file);
console.log("AsposeFontGetBasicProperties => %O",  json.errorCode == 0 ? "Family name : "  + json.familyName + "; Style: " + json.style + "; Font type: " + json.fontType : json.errorText);
```
