---
title: "Font.Convert"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة Font. تحول الخط إلى صيغة أخرى"
type: docs
weight: 160
url: /ar/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

يحوّل الخط إلى تنسيق آخر.

```csharp
public abstract Font Convert(FontType fontType)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | نوع تنسيق الخط للتحويل إليه. |

### قيمة الإرجاع

تم تحويل الخط إلى تنسيق جديد.

## ملاحظات

ملاحظة: الآن يتم دعم أنواع خطوط TTF و CFF فقط.

### انظر أيضًا

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

يحوّل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | نوع تنسيق الخط للتحويل إليه. |
| options | ConversionOptions | الخيارات التي تتحكم في عملية التحويل. |

### قيمة الإرجاع

نتيجة التحويل التي تحتوي على الخط المحول ومعلومات إضافية خاصة بالتحويل، إذا كانت متاحة.

## ملاحظات

ملاحظة: الآن يتم دعم أنواع خطوط TTF و CFF فقط.

### انظر أيضًا

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


