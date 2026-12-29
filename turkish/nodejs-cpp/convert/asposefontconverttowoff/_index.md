---
title: "AsposeFontConvertToWOFF"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Yazı tipini woff formatına dönüştürür"
type: docs
weight: 10
url: /tr/nodejs-cpp/convert/asposefontconverttowoff/
---
## AsposeFontConvertToWOFF function

Yazı tipini WOFF formatına dönüştürür.

```js
function AsposeFontConvertToWOFF(
    fileName,
    fontType
)
```

| Parametre | Tür | Açıklama |
| --------- | ---- | ----------- |
| fileName | string | Dosya adı. |
| fontType | FontType | Dönüştürülecek yazı tipi. |

### Dönüş Değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
|  | errorCode | kod hatası (0 hata yok) |
|  | errorText | metin hatası ("" hata yok) |
|  | fileNameResult | sonuç dosya adı |

### Örnekler

**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log('Aspose.Font for Node.js via C++ example');

AsposeFont().then(AsposeFontModule => {
    //call AsposeFontConvertToWOFF to convert font
    const json = AsposeFontModule.AsposeFontConvertToWOFF(font_file,AsposeFontModule.FontType.TTF);
    console.log("AsposeFontConvert : %O",  json.errorCode == 0 ? font_file + ' => ' + json.fileNameResult : json.errorText);
});
```
**ECMAScript\ES6 js modules**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

const json = AsposeFontModule.AsposeFontConvertToWOFF(font_file,AsposeFontModule.FontType.TTF);
console.log("AsposeFontConvert => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
```

### Ayrıca Bakınız

* function [AsposeFontConvert](../asposefontconvert/)
* enum [FontType](../../enumerations/fonttype/)
