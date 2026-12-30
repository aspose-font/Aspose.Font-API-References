---
title: "Aspose::Font::Ttf::TtfFont فئة"
linktitle: "TtfFont"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Ttf::TtfFont. تمثل خط TrueType (TTF) في C++."
type: docs
weight: 600
url: /ar/cpp/aspose.font.ttf/ttffont/
---
## TtfFont class


تمثل خط TrueType [Font](../../aspose.font/font/) (TTF).

```cpp
class TtfFont : public Aspose::Font::Font
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | يقوم بتحويل [Font](../../aspose.font/font/) إلى تنسيق آخر. |
| [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) override | يقوم بتحويل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) | يقوم بتحويل [Font](../../aspose.font/font/) إلى تنسيق آخر مع مجموعة أحرف محدودة. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) | يقوم بتحويل الخط إلى تنسيق آخر مع مجموعة أحرف محدودة باستخدام خيارات التحويل المحددة. |
| virtual [get_CffFont](./get_cfffont/)() | يحصل على CFF [Font](../../aspose.font/font/) إذا كان موجودًا. |
| [get_Encoding](./get_encoding/)() override | يحصل على ترميز [Font](../../aspose.font/font/). |
| [get_FontDefinition](./get_fontdefinition/)() override | يحصل على تعريف [Font](../../aspose.font/font/). |
| [get_FontFamily](./get_fontfamily/)() override | يحصل أو يضبط عائلة [Font](../../aspose.font/font/). |
| [get_FontName](./get_fontname/)() override | يحصل أو يضبط اسم واجهة [Font](../../aspose.font/font/). |
| [get_FontNames](./get_fontnames/)() override | يحصل على أسماء [Font](../../aspose.font/font/). |
| [get_FontStyle](./get_fontstyle/)() override | يحصل على نمط [Font](../../aspose.font/font/). هذه قيمة محسوبة وممثلة بنوع عام. |
| [get_FontType](./get_fonttype/)() override | يحصل على نوع [Font](../../aspose.font/font/). يُرجع قيمة [FontType.TTF](../../aspose.font/fonttype/). |
| [get_GlyphIdType](./get_glyphidtype/)() override | يحصل على مواصفة نوع معرف الحرف. |
| [get_IsSymbolic](./get_issymbolic/)() | يرجع true في حالة كون [Font](../../aspose.font/font/) رمزيًا. |
| [get_Metrics](./get_metrics/)() override | يحصل على مقاييس [Font](../../aspose.font/font/). |
| [get_NumGlyphs](./get_numglyphs/)() override | يحصل على عدد الحروف في [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() override | يحصل على أسماء Postscript [Font](../../aspose.font/font/). |
| [get_Style](./get_style/)() override | يحصل أو يضبط نمط [Font](../../aspose.font/font/). هذه قيمة سلسلة خام مقدمة من ملف [Font](../../aspose.font/font/). |
| virtual [get_TtfTables](./get_ttftables/)() | يحصل على جداول TTF. |
| [GetAllGlyphIds](./getallglyphids/)() override | يرجع مصفوفة من جميع معرفات الحروف المتاحة في [Font](../../aspose.font/font/). معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. معرف حرف TTF [Font](../../aspose.font/font/) يمكن أن يكون مثيلاً من الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)). دعم عنونة الحروف بالاسم (string) متاح لخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لعناوين الحروف بالاسم. |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يرجع الحرف حسب معرف الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. معرف حرف TTF [Font](../../aspose.font/font/) يمكن أن يكون مثيلاً من الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)). دعم عنونة الحروف بالاسم (string) متاح لخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لعناوين الحروف بالاسم. |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | يرجع الحرف حسب اسم الحرف. دعم عنونة الحروف بالاسم (string) متاح لخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لعناوين الحروف بالاسم. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | يرجع الحرف حسب معرف الحرف. |
| virtual [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | يحصل على حرف (glyph) بواسطة معرف الحرف الممرّر ويملأ القائمة الممرّرة لمعرفات الحروف بمكونات هذا الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. معرف حرف TTF [Font](../../aspose.font/font/) يمكن أن يكون مثالًا على فئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)). دعم عنونة الحروف (سلسلة) للخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF [Font](../../aspose.font/font/) داخل، تُستخدم هياكل CFF لتحديد الحروف بالاسم. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | يحصل على حرف بواسطة اسم الحرف الممرّر ويملأ القائمة الممرّرة لمعرفات الحروف بمكونات هذا الحرف. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | يحصل على حرف بواسطة فهرس الحرف الممرّر ويملأ القائمة الممرّرة لمعرفات الحروف بمكونات هذا الحرف. |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | احصل على تمثيل الحروف للنص. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | يحصل أو يضبط عائلة [Font](../../aspose.font/font/). |
| [set_FontName](./set_fontname/)(System::String) override | يحصل أو يضبط اسم واجهة [Font](../../aspose.font/font/). |
| [set_Style](./set_style/)(System::String) override | يحصل أو يضبط نمط [Font](../../aspose.font/font/). هذه قيمة سلسلة خام مقدمة من ملف [Font](../../aspose.font/font/). |
## انظر أيضًا

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
