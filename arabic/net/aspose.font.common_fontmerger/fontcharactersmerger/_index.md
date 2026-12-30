---
title: "الفئة FontCharactersMerger"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Common_FontMerger.FontCharactersMerger. تعلن عن وظيفة دمج الخطوط من أنواع مختلفة. يلزم وجود زوج من الخطوط لعملية الدمج. يُعتبر أحد الخطوط في هذا الزوج أساسيًا. يعني ذلك أن العديد من الخصائص المتعلقة بالخط المدمج النهائي مثل بنية الترميز للقياسات وغيرها ستُؤخذ من هذا الخط الأساسي. الخط الآخر في هذا الزوج الثانوي يوفر فقط الرموز للخط المدمج النهائي."
type: docs
weight: 150
url: /ar/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

يعلن عن وظائف دمج الخطوط من أنواع مختلفة. يلزم وجود زوج من الخطوط لعملية الدمج. يُعتبر أحد الخطوط في هذا الزوج الخط الأساسي. يعني ذلك أن العديد من الخصائص المتعلقة بالخط المدمج النهائي، مثل المقاييس وبنية الترميز وغيرها، ستُؤخذ من هذا الخط الأساسي. الخط الآخر في الزوج (الثانوي) يوفر فقط الرموز للخط المدمج النهائي.

```csharp
public abstract class FontCharactersMerger
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | يحصل على الخط الأساسي. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | يحصل على الخط الثانوي. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | يدمج الخطوط بناءً على قوائم الرموز الممررة. يبحث عن رمز حرف لكل رمز ممرَّر ويضيف رمز الحرف المكتشف مع الرمز المقابل إلى الخط الجديد الناتج. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للرموز (glyphs) في الخط الناتج بشكل صريح. ليس من الضروري أن يكون الرمز للرمز الذي قدمته موجودًا في الخط الأصلي. المقصود من الرمز الممرَّر هو ربطه بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرَّر عبر معلمة القاموس [code, glyph identifier] هي أن يُؤخذ معرف الرمز فقط من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | يدمج الخطوط بناءً على قوائم رموز الأحرف الممرَّرة. لإنشاء الخط الناتج المطلوب، ما عليك سوى تمرير رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور على الرموز (glyphs) المتعلقة بالرموز الممرَّرة تلقائيًا. على سبيل المثال، إذا أردت تضمين في الخط الناتج رموزًا مرتبطة بالحروف A و B من الخط الأول ورموزًا مرتبطة بالحروف C و D من الخط الثاني، فقط استدعِ هذه الطريقة كما يلي: |

### انظر أيضًا

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


