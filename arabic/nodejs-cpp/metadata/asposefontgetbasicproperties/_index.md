---
title: "AsposeFontGetBasicProperties"
second_title: "Aspose.Font لـ JavaScript عبر C++"
description: "يرجع خصائص الخط الأساسية: اسم العائلة، النمط، ونوع الخط."
type: docs
url: /ar/nodejs-cpp/metadata/asposefontgetbasicproperties/
---
## AsposeFontGetBasicProperties function

_يرجع خصائص الخط الأساسية: اسم العائلة، النمط، ونوع الخط._

```js
function AsposeFontGetBasicProperties(
    fileBlob,
    fileName
)
```

| معامل | نوع | الوصف |
| --------- | ---- | ----------- |
| fileBlob | كائن Blob | محتوى الخط المصدر للتحويل. |
| fileName | سلسلة | اسم الملف. |

### قيمة الإرجاع

كائن JSON
| حقل | الوصف |
| ----- | ----------- |
|  | errorCode | رمز الخطأ (0 لا يوجد خطأ) |
|  | errorText | نص الخطأ ("" لا يوجد خطأ) |
|  | familyName | اسم عائلة الخط |
|  | style | نمط الخط |
|  | fontType | نوع الخط |

### أمثلة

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
