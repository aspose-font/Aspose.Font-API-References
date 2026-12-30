---
title: "طريقة Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts"
linktitle: "MergeFonts"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts. يدمج الخطوط بناءً على قوائم الرموز (glyphs) الممررة. يبحث عن رمز حرف لكل رمز ممرّر ويضيف رمز الحرف المكتشف مع الرمز المقابل إلى الخط الجديد الناتج في C++."
type: docs
weight: 300
url: /ar/cpp/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## FontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


يدمج الخطوط بناءً على قوائم glyphs الممررة. يبحث عن رمز حرف لكل glyph ممرر ويضيف رمز الحرف المكتشف مع الرمز المقابل إلى الخط الجديد الناتج.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &primaryFontGlyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &secondaryFontGlyphs, const System::String &newFontName)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| primaryFontGlyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | قائمة الرموز (glyphs) التي يجب أخذها من الخط الأساسي |
| secondaryFontGlyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | قائمة الرموز (glyphs) التي يجب أخذها من الخط الثانوي |
| newFontName | const System::String\& | الاسم المطلوب للخط الناتج |

### ReturnValue

الخط المدمج

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
## FontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


يدمج الخطوط بناءً على قوائم رموز الأحرف التي تم تمريرها. لإنشاء الخط الناتج المطلوب فقط مرّر رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور تلقائيًا على [Glyphs](../../../aspose.font.glyphs/) المتعلقة بالرموز التي تم تمريرها. على سبيل المثال، إذا كنت تريد تضمين glyphs المتعلقة بالحروف A و B من الخط الأول و glyphs المتعلقة بالحروف C و D من الخط الثاني في الخط الناتج، فقط استدعِ هذه الطريقة هكذا: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &primaryFontCharCodes, const System::ArrayPtr<uint32_t> &secondaryFontCharCodes, const System::String &newFontName)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| primaryFontCharCodes | const System::ArrayPtr\<uint32_t\>\& | الرموز التي يجب أخذها من الخط الأساسي |
| secondaryFontCharCodes | const System::ArrayPtr\<uint32_t\>\& | الرموز التي يجب أخذها من الخط الثانوي |
| newFontName | const System::String\& | الاسم المطلوب للخط الناتج |

### ReturnValue

الخط المدمج

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
## FontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للglyphs في الخط الناتج صراحةً. ليس من الضروري أن يكون الرمز للglyph الذي قدمته موجودًا في الخط الأصلي. معنى الرمز الممرر هو أنه سيُربط بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرر عبر معلمة القاموس [code, glyph identifier] هي أن معرف glyph فقط سيُؤخذ من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &primaryFontDict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &secondaryFontDict, const System::String &newFontName)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| primaryFontDict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | القاموس مع أزواج [symbol code, glyph identifier] من الخط الأساسي |
| secondaryFontDict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | القاموس مع أزواج [symbol code, glyph identifier] من الخط الثانوي |
| newFontName | const System::String\& | الاسم المطلوب للخط الناتج |

### ReturnValue

الخط المدمج

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
