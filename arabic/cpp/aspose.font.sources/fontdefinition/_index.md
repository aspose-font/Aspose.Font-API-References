---
title: "فئة Aspose::Font::Sources::FontDefinition"
linktitle: "FontDefinition"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Sources::FontDefinition. تمثل تعريف مجموعة ملفات الخط. تحتوي هذه الفئة على حقول لا تتعلق ببيانات الخط الداخلية. تصف هذه الحقول موضع الخط وبيانات أخرى اللازمة لتحميل الخط من مصدر خط ما (ملف، ذاكرة، إلخ) في C++."
type: docs
weight: 300
url: /ar/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


تمثل تعريف مجموعة ملفات [Font](../../aspose.font/font/). تحتوي هذه الفئة على حقول لا تتعلق ببيانات الخط الداخلية. تصف هذه الحقول موضع الخط وبيانات أخرى اللازمة لتحميل الخط من مصدر خط ما (ملف، ذاكرة، إلخ).

```cpp
class FontDefinition : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) بملف واحد. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) بملف واحد. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) بملف واحد. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) بملف واحد. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) بملف واحد. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) بملف واحد. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) متعدد الملفات. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) متعدد الملفات. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) متعدد الملفات. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | ينشئ تعريف [Font](../../aspose.font/font/) متعدد الملفات. |
| [get_FileDefinitions](./get_filedefinitions/)() const | يحصل على مجموعة تعريفات الملفات. |
| virtual [get_FontName](./get_fontname/)() | يعيد اسم [Font](../../aspose.font/font/). |
| virtual [get_FontNames](./get_fontnames/)() | يحصل على أسماء [Font](../../aspose.font/font/) كـ [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| [get_FontType](./get_fonttype/)() const | يحصل على نوع [Font](../../aspose.font/font/). |
| virtual [get_PostscriptName](./get_postscriptname/)() | يحصل على اسم [Font](../../aspose.font/font/) بوستسكريبت. |
| [get_PostscriptNames](./get_postscriptnames/)() const | يحصل على أسماء [Font](../../aspose.font/font/) بوستسكريبت كـ [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | يعيد [FontDefinition](./) لملف الخط ونوع الخط. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | يعيد [FontDefinition](./) لمصدر تدفق الخط ونوع الخط. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
