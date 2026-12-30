---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger فئة"
linktitle: "FontCharactersMerger"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger فئة. يعلن عن الوظيفة لدمج الخطوط من أنواع مختلفة. يلزم وجود زوج من الخطوط لعملية الدمج. يُعتبر أحد الخطوط في هذا الزوج أساسيًا. يعني ذلك أن العديد من الخصائص المتعلقة بالخط المدمج النهائي، مثل المقاييس، بنية الترميز وغيرها، ستؤخذ من هذا الخط الأساسي. الخط الآخر في هذا الزوج (الثانوي) يوفر فقط glyphs للخط المدمج النهائي في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class


يعلن عن وظيفة دمج الخطوط من أنواع مختلفة. يلزم زوج من الخطوط لعملية الدمج. يُعتبر أحد الخطوط في هذا الزوج أساسيًا. وهذا يعني أن العديد من الخصائص المتعلقة بالخط المدمج النهائي، مثل المقاييس، بنية الترميز وغيرها، ستُؤخذ من هذا الخط الأساسي. الخط الآخر في الزوج (الثانوي) يوفر فقط الرموز للخط المدمج النهائي.

```cpp
class FontCharactersMerger : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_PrimaryFont](./get_primaryfont/)() | يحصل على الخط الأساسي. |
| virtual [get_SecondaryFont](./get_secondaryfont/)() | يحصل على الخط الثانوي. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | يدمج الخطوط بناءً على قوائم glyphs الممررة. يبحث عن رمز حرف لكل glyph ممرر ويضيف رمز الحرف المكتشف مع الرمز المقابل إلى الخط الجديد الناتج. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | يدمج الخطوط بناءً على قوائم رموز الأحرف الممررة. لإنشاء الخط الناتج المطلوب، ما عليك سوى تمرير رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور تلقائيًا على [Glyphs](../../aspose.font.glyphs/) المتعلقة بالرموز الممررة. على سبيل المثال، إذا كنت تريد تضمين في الخط الناتج الرموز المتعلقة بالحروف A و B من الخط الأول والرموز المتعلقة بالحروف C و D من الخط الثاني، فقط استدعِ هذه الطريقة هكذا: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للglyphs في الخط الناتج صراحةً. ليس من الضروري أن يكون الرمز للglyph الذي قدمته موجودًا في الخط الأصلي. معنى الرمز الممرر هو أنه سيُربط بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرر عبر معلمة القاموس [code, glyph identifier] هي أن معرف glyph فقط سيُؤخذ من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Common_FontMerger](../)
* Library [Aspose.Font for C++](../../)
