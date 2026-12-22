---
title: "فئة Aspose::Font::TtfHelpers::IFontCharactersMerger"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::TtfHelpers::IFontCharactersMerger. تُعلن عن وظائف المساعدين لدمج خطوط TrueType. الخط الذي يُمرَّر كمعامل font1 يُعتبر أساسيًا. وهذا يعني أن العديد من الخصائص المتعلقة بالخط المدمج النهائي، مثل المقاييس، بنية الترميز وغيرها، سيتم أخذها من هذا الخط الأساسي في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


تُعلن عن وظائف المساعدين لدمج خطوط TrueType. [Font](../../aspose.font/font/) الذي يُمرَّر كمعامل font1 يُعتبر أساسيًا. وهذا يعني أن العديد من الخصائص المتعلقة بالخط المدمج النهائي، مثل المقاييس، بنية الترميز وغيرها، سيتم أخذها من هذا الخط الأساسي.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | يدمج الخطوط بناءً على قوائم القوالب المرسلة. يبحث عن رمز حرف لكل قالب مرسل ويضيف رمز الحرف المكتشف مع القالب المقابل إلى الخط الجديد الناتج. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | يدمج الخطوط بناءً على قوائم رموز الأحرف الممررة. لإنشاء الخط الناتج المطلوب، ما عليك سوى تمرير رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور تلقائيًا على [Glyphs](../../aspose.font.glyphs/) المتعلقة بالرموز الممررة. على سبيل المثال، إذا كنت تريد تضمين في الخط الناتج الرموز المتعلقة بالحروف A و B من الخط الأول والرموز المتعلقة بالحروف C و D من الخط الثاني، فقط استدعِ هذه الطريقة هكذا: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للglyphs في الخط الناتج صراحةً. ليس من الضروري أن يكون الرمز للglyph الذي قدمته موجودًا في الخط الأصلي. معنى الرمز الممرر هو أنه سيُربط بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرر عبر معلمة القاموس [code, glyph identifier] هي أن معرف glyph فقط سيُؤخذ من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
