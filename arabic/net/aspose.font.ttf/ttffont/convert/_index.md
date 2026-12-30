---
title: "TtfFont.Convert"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة TtfFont. تحول الخط إلى تنسيق آخر"
type: docs
weight: 160
url: /ar/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

يحوّل الخط إلى تنسيق آخر.

```csharp
public override Font Convert(FontType fontType)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | نوع تنسيق الخط للتحويل إليه. |

### قيمة الإرجاع

تم تحويل الخط إلى تنسيق جديد.

## ملاحظات

ملاحظة: الآن يتم دعم أنواع خطوط TTF و CFF فقط.

### انظر أيضًا

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

يحوّل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

يحوّل الخط إلى تنسيق آخر مع مجموعة أحرف محدودة

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | نوع تنسيق الخط للتحويل إليه. |
| limitingCharacterSet | ICollection`1 | مجموعة من رموز الأحرف التي تحدد أي glyphs تُضمّن في الخط الناتج. مرّر null لتحويل الخط دون تقييد مجموعة glyphs. |

### قيمة الإرجاع

تم تحويل الخط إلى تنسيق جديد.

## ملاحظات

ملاحظة: الآن يتم دعم أنواع خطوط TTF و CFF فقط.

### انظر أيضًا

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

يحوِّل الخط إلى تنسيق آخر مع تحديد مجموعة الأحرف باستخدام خيارات التحويل المحددة.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | نوع تنسيق الخط للتحويل إليه. |
| limitingCharacterSet | ICollection`1 | مجموعة من رموز الأحرف التي تحدد أي glyphs تُضمّن في الخط الناتج. مرّر null لتحويل الخط دون تقييد مجموعة glyphs. |
| options | ConversionOptions | الخيارات التي تتحكم في عملية التحويل. |

### قيمة الإرجاع

نتيجة التحويل التي تحتوي على الخط المحول ومعلومات إضافية خاصة بالتحويل، إذا كانت متاحة

### انظر أيضًا

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


