---
title: "IFontCharactersMerger.MergeFonts"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة IFontCharactersMerger. يدمج الخطوط بناءً على قوائم glyphs الممررة. يبحث عن رمز حرف لكل glyph ممرر ويضيف رمز الحرف المكتشف مع glyph المقابل إلى الخط الجديد الناتج"
type: docs
weight: 10
url: /ar/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

يدمج الخطوط بناءً على قوائم glyph الممررة. يبحث عن رمز حرف لكل glyph ممرر ويضيف رمز الحرف المكتشف مع glyph المقابل إلى الخط الجديد الناتج.

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | قائمة الرموز من الخط الأول |
| font2Glyphs | GlyphId[] | قائمة الرموز من الخط الثاني |
| newFontName | سلسلة | الاسم المطلوب للخط الناتج |

### قيمة الإرجاع

خط مدمج

### انظر أيضًا

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

يدمج الخطوط بناءً على قوائم رموز الأحرف الممرَّرة. لإنشاء الخط الناتج المطلوب، ما عليك سوى تمرير رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور على الرموز (glyphs) المتعلقة بالرموز الممرَّرة تلقائيًا. على سبيل المثال، إذا أردت تضمين في الخط الناتج رموزًا مرتبطة بالحروف A و B من الخط الأول ورموزًا مرتبطة بالحروف C و D من الخط الثاني، فقط استدعِ هذه الطريقة كما يلي:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| font1CharCodes | UInt32[] | الأكواد التي يجب أخذها من الخط الأول |
| font2CharCodes | UInt32[] | الأكواد التي يجب أخذها من الخط الثاني |
| newFontName | سلسلة | الاسم المطلوب للخط الناتج |

### قيمة الإرجاع

خط مدمج

### انظر أيضًا

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للرموز (glyphs) في الخط الناتج بشكل صريح. ليس من الضروري أن يكون الرمز للرمز الذي قدمته موجودًا في الخط الأصلي. المقصود من الرمز الممرَّر هو ربطه بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرَّر عبر معلمة القاموس [code, glyph identifier] هي أن يُؤخذ معرف الرمز فقط من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| font1Dict | IDictionary`2 | قاموس مع أزواج [symbol code, glyph identifier] من الخط الأول |
| font2Dict | IDictionary`2 | قاموس مع أزواج [symbol code, glyph identifier] من الخط الثاني |
| newFontName | سلسلة | الاسم المطلوب للخط الناتج |

### قيمة الإرجاع

خط مدمج

### انظر أيضًا

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


