---
title: "Aspose::Font::Cff::CffFont class"
linktitle: "CffFont"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Cff::CffFont class. يمثل تنسيق الخط المدمج (CFF) في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font.cff/cfffont/
---
## CffFont class


يمثل تنسيق الخط المدمج [Font](../../aspose.font/font/) (CFF).

```cpp
class CffFont : public Aspose::Font::Font
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | يقوم بتحويل [Font](../../aspose.font/font/) إلى تنسيق آخر. |
| [get_CommonFontsSettings](./get_commonfontssettings/)() const | يحصل/يضبط الإعدادات المشتركة لخطوط CFF. تُستخدم هذه الإعدادات في سيناريوهات مختلفة ويمكن تغييرها لكل خط على حدة. |
| [get_Encoding](./get_encoding/)() override | يحصل على ترميز [Font](../../aspose.font/font/). |
| [get_FontDefinition](./get_fontdefinition/)() override | يحصل على تعريف [Font](../../aspose.font/font/). |
| [get_FontFamily](./get_fontfamily/)() override | يحصل على عائلة [Font](../../aspose.font/font/). لم يتم تنفيذ مُعيّن عائلة [Font](../../aspose.font/font/) بعد. |
| [get_FontName](./get_fontname/)() override | يحصل على اسم واجهة [Font](../../aspose.font/font/). |
| [get_FontNames](./get_fontnames/)() override | احصل على أسماء [Font](../../aspose.font/font/). |
| [get_FontStyle](./get_fontstyle/)() override | يحصل على نمط [Font](../../aspose.font/font/). هذه قيمة محسوبة وممثلة بنوع عام. |
| [get_FontType](./get_fonttype/)() override | يحصل على نوع [Font](../../aspose.font/font/). يرجع قيمة [FontType.CFF](../../aspose.font/fonttype/). |
| [get_GlyphIdType](./get_glyphidtype/)() override | يحصل على مواصفة نوع معرف الحرف. |
| [get_IsCidKeyedFont](./get_iscidkeyedfont/)() | يحصل على القيمة التي تشير إلى أن الخط [Font](../../aspose.font/font/) مُعرّف بـ cid-keyed. |
| [get_Metrics](./get_metrics/)() override | يحصل على مقاييس [Font](../../aspose.font/font/). |
| [get_NumGlyphs](./get_numglyphs/)() override | يحصل على عدد الحروف في [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() override | يحصل على أسماء الخط PostScript [Font](../../aspose.font/font/). |
| [get_Style](./get_style/)() override | يحصل على نمط الخط [Font](../../aspose.font/font/). هذه قيمة نصية خام مقدمة من ملف الخط [Font](../../aspose.font/font/). |
| [get_TopDictDataProvider](./get_topdictdataprovider/)() | يحصل على المُدخل للوصول إلى أول DICT من المستوى الأعلى في بنية Top DICT INDEX. |
| [GetAllGlyphIds](./getallglyphids/)() override | يرجع مصفوفة من جميع معرّفات الرموز (glyph ids) المتاحة في الخط [Font](../../aspose.font/font/). معرّف الرمز هو رقم فريد للرمز، يعتمد على نوع الخط. يمكن أن يكون معرّف رمز CFF [Font](../../aspose.font/font/) مثالًا على الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)). |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يرجع الرمز حسب معرّف الرمز. معرّف الرمز هو رقم فريد للرمز، يعتمد على نوع الخط. يمكن أن يكون معرّف رمز CFF [Font](../../aspose.font/font/) مثالًا على الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)). |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | يرجع الرمز حسب اسم الرمز. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | يرجع الحرف حسب معرف الحرف. |
| [GetIndexDataProvider](./getindexdataprovider/)(CffDataProviders::CffIndexProviderType) | يحصل على الموفر لنوع بنية CFF INDEX المحدد. |
| [set_CommonFontsSettings](./set_commonfontssettings/)(const System::SharedPtr\<CffFontsSettings\>\&) | يحصل/يضبط الإعدادات المشتركة لخطوط CFF. تُستخدم هذه الإعدادات في سيناريوهات مختلفة ويمكن تغييرها لكل خط على حدة. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | يحصل على عائلة [Font](../../aspose.font/font/). لم يتم تنفيذ مُعيّن عائلة [Font](../../aspose.font/font/) بعد. |
| [set_FontName](./set_fontname/)(System::String) override | يضبط اسم واجهة الخط [Font](../../aspose.font/font/). |
| [set_Style](./set_style/)(System::String) override | يضبط نمط الخط [Font](../../aspose.font/font/). هذه قيمة نصية خام مقدمة من ملف الخط [Font](../../aspose.font/font/). |
## انظر أيضًا

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
