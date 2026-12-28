---
title: "AsposeFontConvert"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Yazı tipini başka bir formata dönüştürür"
type: docs
weight: 10
url: /tr/nodejs-cpp/convert/asposefontconvert/
---
## AsposeFontConvert function

Yazı tipini başka bir formata dönüştürür.

```js
function AsposeFontConvert(
    fileName,
    fontType,
    fontSavingFormat
)
```

| Parametre | Tür | Açıklama |
| --------- | ---- | ----------- |
| fileName | string | Dosya adı. |
| fontType | FontType | Dönüştürülecek yazı tipi. |
| fontSavingFormat | FontSavingFormats | Dönüştürülecek Font formatı. |

### Dönüş Değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
|  | errorCode | kod hatası (0 hata yok) |
|  | errorText | metin hatası ("" hata yok) |
|  | fileNameResult | sonuç dosya adı |

### Açıklamalar

Not: TTF Font türü artık yalnızca desteklenmektedir.

### Örnekler

**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log('Aspose.Font for Node.js via C++ example');

AsposeFont().then(AsposeFontModule => {
    //call AsposeFontConvert to convert font
    const json = AsposeFontModule.AsposeFontConvert(font_file,AsposeFontModule.FontType.TTF,AsposeFontModule.FontSavingFormats.WOFF);
    console.log("AsposeFontConvert : %O",  json.errorCode == 0 ? font_file + ' => ' + json.fileNameResult : json.errorText);
});
```
**ECMAScript\ES6 js modules**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

const json = AsposeFontModule.AsposeFontConvert(font_file,AsposeFontModule.FontType.TTF,AsposeFontModule.FontSavingFormats.WOFF);
console.log("AsposeFontConvert => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
```

### Ayrıca Bakınız

* enum [FontType](../../enumerations/fonttype/)
* enum [FontSavingFormats](../../enumerations/fontsavingformats/)
