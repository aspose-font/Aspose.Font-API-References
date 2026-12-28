---
title: "FontCharactersMerger.MergeFonts"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة FontCharactersMerger. تدمج الخطوط بناءً على قوائم glyphs المرسلة. تبحث عن رمز حرف لكل glyph مرسل وتضيف رمز الحرف المكتشف مع glyph المقابل إلى الخط الجديد الناتج"
type: docs
weight: 30
url: /ar/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

يدمج الخطوط بناءً على قوائم الرموز الممررة. يبحث عن رمز حرف لكل رمز ممرَّر ويضيف رمز الحرف المكتشف مع الرمز المقابل إلى الخط الجديد الناتج.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | قائمة glyphs التي سيتم أخذها من الخط الأساسي |
| secondaryFontGlyphs | GlyphId[] | قائمة glyphs التي سيتم أخذها من الخط الثانوي |
| newFontName | سلسلة | الاسم المطلوب للخط الناتج |

### قيمة الإرجاع

خط مدمج

### انظر أيضًا

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

يدمج الخطوط بناءً على قوائم رموز الأحرف الممرَّرة. لإنشاء الخط الناتج المطلوب، ما عليك سوى تمرير رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور على الرموز (glyphs) المتعلقة بالرموز الممرَّرة تلقائيًا. على سبيل المثال، إذا أردت تضمين في الخط الناتج رموزًا مرتبطة بالحروف A و B من الخط الأول ورموزًا مرتبطة بالحروف C و D من الخط الثاني، فقط استدعِ هذه الطريقة كما يلي:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | الأكواد التي يجب أخذها من الخط الأساسي |
| secondaryFontCharCodes | UInt32[] | الأكواد التي يجب أخذها من الخط الثانوي |
| newFontName | سلسلة | الاسم المطلوب للخط الناتج |

### قيمة الإرجاع

خط مدمج

### انظر أيضًا

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للرموز (glyphs) في الخط الناتج بشكل صريح. ليس من الضروري أن يكون الرمز للرمز الذي قدمته موجودًا في الخط الأصلي. المقصود من الرمز الممرَّر هو ربطه بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرَّر عبر معلمة القاموس [code, glyph identifier] هي أن يُؤخذ معرف الرمز فقط من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | قاموس يحتوي على أزواج [symbol code, glyph identifier] من الخط الأساسي |
| secondaryFontDict | IDictionary`2 | قاموس يحتوي على أزواج [symbol code, glyph identifier] من الخط الثانوي |
| newFontName | سلسلة | الاسم المطلوب للخط الناتج |

### قيمة الإرجاع

خط مدمج

### انظر أيضًا

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


