---
title: "الفئة TtfToCffConversionOptions"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Conversion.TtfToCffConversionOptions. تمثل خيارات تحويل خط TrueType إلى صيغة CFF."
type: docs
weight: 180
url: /ar/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

يمثل خيارات تحويل خط TrueType إلى تنسيق CFF.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | البناء الافتراضي. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | يحدد اسم خط CFF الذي يتم إنشاؤه عند تحويل خط TrueType إلى CFF. إذا كان فارغًا، يُستخدم اسم خط TrueType الأصلي. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | يحدد ما إذا كان سيتم إنشاء خط CFF بنظام CID عند تحويل خط TrueType إلى CFF. إذا كان `true`، يتم إنشاء خط CFF بنظام CID، مما يسمح بالحفاظ على ما يصل إلى 65,535 رمزًا من الخط TrueType الأصلي، ولكن بدون معلومات الترميز. إذا كان `false`، يتم إنشاء خط CFF عادي، مما يسمح بالحفاظ على معلومات الترميز، لكن يحد عدد الرموز المشفرة إلى 255. القيمة الافتراضية هي `true`. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | يحدد مكوّن Ordering لمشغل ROS (Registry, Ordering, Supplement) للخط CFF بنظام CID المُنشأ. تُستخدم هذه القيمة فقط عندما يتم تعيين [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) إلى `true`. القيمة الافتراضية هي "Identity". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | يحدد مكوّن Registry لمشغل ROS (Registry, Ordering, Supplement) للخط CFF بنظام CID المُنشأ. تُستخدم هذه القيمة فقط عندما يتم تعيين [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) إلى `true`. القيمة الافتراضية هي "Adobe". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | يحدد مكوّن Supplement لمشغل ROS (Registry, Ordering, Supplement) للخط CFF بنظام CID المُنشأ. تُستخدم هذه القيمة فقط عندما يتم تعيين [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) إلى `true`. القيمة الافتراضية هي 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | الاستراتيجية المستخدمة لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من TTF إلى صيغة CFF. يتم استخدام خيار SearchForDuplicates بشكل افتراضي. |

### انظر أيضًا

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


