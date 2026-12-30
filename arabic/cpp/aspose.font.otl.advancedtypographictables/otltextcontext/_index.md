---
title: "فئة Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext"
linktitle: "OtlTextContext"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext. تمثل سياق النص في مفهوم معالجة تخطيط OpenType في C++."
type: docs
weight: 1200
url: /ar/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


يمثل سياق النص في مفهوم معالجة تخطيط OpenType.

```cpp
class OtlTextContext : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | مصمم للاحتفاظ بنتائج تحليل النص المدخل باتجاهية ثنائية الاتجاه (Bidi). |
| [get_CurrentFeature](./get_currentfeature/)() const | مرجع للميزة المطبقة على الخط في الوقت الحالي. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | يعيد الخط الذي يمتلك سياق تخطيط OpenType الحالي. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | يجب ضبط هذا المتغير في حال تم تطبيق أي عمليات بحث GPOS مرة واحدة على أي حرف. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | يضبط مسألة حساب عرض حرف العلامة. إذا كان true تُعتبر عرض العلامة 0، وإلا يجب استخدام العرض المتقدم للحرف. اعتبار عرض العلامة 0 لعمليات البحث المتعلقة بالتموضع قد يكون ذا معنى للغات العربية والسريانية. |
| [get_IsOtlFont](./get_isotlfont/)() const | يكشف ما إذا كان الدعم لـ [Otl](../../aspose.font.otl/) يمكن توفيره لنص السياق. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | يعيد النص المدخل. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | مرجع للميزة المطبقة على الخط في الوقت الحالي. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | يجب ضبط هذا المتغير في حال تم تطبيق أي عمليات بحث GPOS مرة واحدة على أي حرف. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | يضبط المتغير IsMarksWithZero. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
