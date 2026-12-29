---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font لـ Node.js عبر C++"
description: "الحصول على معلومات (البيانات الوصفية) من ملف الخط."
type: docs
url: /ar/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_احصل على أسماء الرموز في الخط._

```js
function AsposeFontGetGlyphNames(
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
|  | glyphNames | أسماء الرموز |

### أمثلة

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
