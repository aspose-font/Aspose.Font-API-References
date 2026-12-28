---
title: "الفئة Font"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Font. تمثل الفئة الأساسية Font"
type: docs
weight: 310
url: /ar/net/aspose.font/font/
---
## Font class

يمثل الفئة الأساسية Font.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | يحصل على ترميز الخط. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | يحصل على تعريف الخط. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | يحصل أو يضبط عائلة الخط. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | يحصل أو يضبط اسم واجهة الخط. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | يحصل على أسماء الخط. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | يحصل على وظيفة حفظ الخط. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | يحصل على نمط الخط. هذه قيمة محسوبة وممثلة بنوع عام. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | يحصل على نوع Font. Type1، TrueType إلخ. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | الوصول إلى رموز الخط. يسترجع الرموز ومعرفات الرموز. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | مواصفات نوع معرف Glyph. للمستهلكين الذين يحتاجون إلى معرفة النوع الحقيقي لـ 'bytes[]'. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | يحصل على مقاييس الخط. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | يحصل على عدد الرموز في الخط. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | يحصل على أسماء الخط postscript. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | يحصل أو يضبط نمط الخط. هذه قيمة نصية خام مقدمة من ملف الخط. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | يفتح خطًا باستخدام كائن FontDefinition. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | يفتح خطًا باستخدام نوع الخط ومصفوفة بايتات بيانات الخط. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | يفتح خطًا، باستخدام نوع الخط ومصدر الدفق. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | يفتح خطًا، باستخدام نوع الخط واسم ملف الخط. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | يحوّل الخط إلى تنسيق آخر. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | يحوّل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | يرجع جميع معرفات glyph المتاحة في Font. معرف glyph هو رقم فريد للglyph، وهو يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم glyph، وهو مثال على الفئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | يرجع glyph بناءً على معرف glyph. معرف glyph هو رقم فريد للglyph، وهو يعتمد على نوع الخط. GlyphId - كائن مشتق. على سبيل المثال: معرف Type1 هو اسم glyph، وهو مثال على الفئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | يحصل على تمثيل القوالب للنص. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | يحفظ الخط بالتنسيق الأصلي. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | يحفظ الخط بالتنسيق الأصلي. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | يحفظ الخط بالتنسيق المحدد. |

### انظر أيضًا

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


