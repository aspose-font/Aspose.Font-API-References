---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts طريقة"
linktitle: "MergeFonts"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts. يدمج الخطوط بناءً على قوائم الحروف المرسلة. يبحث عن رمز حرف لكل حرف مرسل ويضيف رمز الحرف الموجود مع الحرف المقابل إلى الخط الجديد الناتج في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


يدمج الخطوط بناءً على قوائم القوالب المرسلة. يبحث عن رمز حرف لكل قالب مرسل ويضيف رمز الحرف المكتشف مع القالب المقابل إلى الخط الجديد الناتج.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font1Glyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font2Glyphs, const System::String &newFontName)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font1Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | قائمة الحروف من الخط الأول |
| font2Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | قائمة الحروف من الخط الثاني |
| newFontName | const System::String\& | الاسم المطلوب للخط الناتج |

### ReturnValue

الخط المدمج

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


يدمج الخطوط بناءً على قوائم رموز الأحرف التي تم تمريرها. لإنشاء الخط الناتج المطلوب فقط مرّر رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور تلقائيًا على [Glyphs](../../../aspose.font.glyphs/) المتعلقة بالرموز التي تم تمريرها. على سبيل المثال، إذا كنت تريد تضمين glyphs المتعلقة بالحروف A و B من الخط الأول و glyphs المتعلقة بالحروف C و D من الخط الثاني في الخط الناتج، فقط استدعِ هذه الطريقة هكذا: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &font1CharCodes, const System::ArrayPtr<uint32_t> &font2CharCodes, const System::String &newFontName)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font1CharCodes | const System::ArrayPtr\<uint32_t\>\& | الرموز التي سيتم أخذها من الخط الأول |
| font2CharCodes | const System::ArrayPtr\<uint32_t\>\& | الرموز التي سيتم أخذها من الخط الثاني |
| newFontName | const System::String\& | الاسم المطلوب للخط الناتج |

### ReturnValue

الخط المدمج

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للglyphs في الخط الناتج صراحةً. ليس من الضروري أن يكون الرمز للglyph الذي قدمته موجودًا في الخط الأصلي. معنى الرمز الممرر هو أنه سيُربط بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرر عبر معلمة القاموس [code, glyph identifier] هي أن معرف glyph فقط سيُؤخذ من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font1Dict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font2Dict, const System::String &newFontName)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font1Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | قاموس يحتوي على أزواج [symbol code, glyph identifier] من الخط الأول |
| font2Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | قاموس يحتوي على أزواج [symbol code, glyph identifier] من الخط الثاني |
| newFontName | const System::String\& | الاسم المطلوب للخط الناتج |

### ReturnValue

الخط المدمج

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
