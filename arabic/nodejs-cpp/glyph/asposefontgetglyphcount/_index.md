---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font لـ Node.js عبر C++"
description: "الحصول على معلومات (البيانات الوصفية) من ملف الخط."
type: docs
url: /ar/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_احصل على عدد الرموز في الخط._

```js
function AsposeFontGetGlyphCount(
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
|  | glyphCount | عدد الرموز |

### أمثلة

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
