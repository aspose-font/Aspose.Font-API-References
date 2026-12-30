---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font لـ Node.js عبر C++"
description: "الحصول على معلومات (البيانات الوصفية) من ملف الخط."
type: docs
url: /ar/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_احصل على عدد الرموز في الخط._

```js
function AsposeFontGetMetrics(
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
|  | المقاييس | كائن JSON |
| * الصعود |
| * النزول |
| * الفجوة بين السطور |
| * أقصى عرض متقدم |
| * الحد الأدنى للجانب الأيسر |
| * الحد الأدنى للجانب الأيمن |
| * أقصى امتداد سيني |

### أمثلة

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

