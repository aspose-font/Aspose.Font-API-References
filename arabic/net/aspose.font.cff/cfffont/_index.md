---
title: "الفئة CffFont"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Cff.CffFont. تمثّل Compact Font Format CFF"
type: docs
weight: 30
url: /ar/net/aspose.font.cff/cfffont/
---
## CffFont class

يمثل تنسيق الخط المدمج (CFF).

```csharp
public class CffFont : Font
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | يحصل/يضبط الإعدادات المشتركة لخطوط CFF. تُستخدم هذه الإعدادات في سيناريوهات مختلفة ويمكن تعديلها لكل خط على حدة. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | يحصل على ترميز الخط. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | يحصل على تعريف الخط. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | يحصل على عائلة الخط. لم يتم تنفيذ مُعيّن عائلة الخط بعد. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | يحصل أو يضبط اسم واجهة الخط. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | احصل على أسماء الخط. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | يحصل على وظيفة حفظ الخط. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | يحصل على نمط الخط. هذه قيمة محسوبة وممثلة بنوع عام. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | يحصل على نوع الخط. يُعيد القيمة FontType.CFF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | الوصول إلى رموز الخط. يسترجع الرموز ومعرفات الرموز. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | يحصل على مواصفة نوع معرف الرمز. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | يحصل على القيمة التي تشير إلى أن الخط يستخدم cid-keyed. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | يحصل على مقاييس الخط. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | يحصل على عدد الرموز في الخط. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | يحصل على أسماء الخط postscript. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | يحصل أو يضبط نمط الخط. هذه قيمة سلسلة خام تُوفرها ملف الخط. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | يحصل على الواصل لأول DICT من المستوى الأعلى في بنية Top DICT INDEX. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | يحوّل الخط إلى تنسيق آخر. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | يحوّل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | يعيد مصفوفة من جميع معرفات القوالب المتاحة في الخط. معرف القالب هو رقم فريد للقالب، يعتمد على نوع الخط. يمكن أن يكون معرف القالب في خط CFF مثالًا على الفئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) class أو الفئة ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) class. |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | يعيد القالب بناءً على معرف القالب. معرف القالب هو رقم فريد للقالب، يعتمد على نوع الخط. يمكن أن يكون معرف القالب في خط CFF مثالًا على الفئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) class أو الفئة ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) class. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | يعيد القالب بناءً على اسم القالب. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | يعيد glyph حسب معرّف glyph. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | يحصل على تمثيل القوالب للنص. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | يحصل على الموفر للنوع المحدد من بنية CFF INDEX. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | يحفظ الخط بالتنسيق الأصلي. |
| virtual [Save](../../aspose.font/font/save/)(string) | يحفظ الخط بالتنسيق الأصلي. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | يحفظ الخط بالتنسيق المحدد. |

### انظر أيضًا

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


