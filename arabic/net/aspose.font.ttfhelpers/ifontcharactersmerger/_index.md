---
title: "الواجهة IFontCharactersMerger"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الواجهة Aspose.Font.TtfHelpers.IFontCharactersMerger. تعلن عن وظائف المساعدين لدمج خطوط TrueType. الخط الذي يُمرّر كمعامل font1 يُعتبر الخط الأساسي. هذا يعني أن العديد من الخصائص المتعلقة بالخط المدمج النهائي مثل بنية الترميز والقياسات وغيرها ستُؤخذ من هذا الخط الأساسي."
type: docs
weight: 1030
url: /ar/net/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger interface

يعلن عن وظائف المساعدين لدمج خطوط TrueType. يُعتبر الخط الممرَّر كمعامل font1 هو الأساسي. وهذا يعني أن العديد من الخصائص المتعلقة بالخط المدمج النهائي، مثل القياسات، بنية التشفير وغيرها، ستُؤخذ من هذا الخط الأساسي.

```csharp
public interface IFontCharactersMerger
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | يدمج الخطوط بناءً على قوائم glyph الممررة. يبحث عن رمز حرف لكل glyph ممرر ويضيف رمز الحرف المكتشف مع glyph المقابل إلى الخط الجديد الناتج. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | تم تصميم نسخة هذه الطريقة للحالات التي تريد فيها تعيين رموز الأحرف للرموز (glyphs) في الخط الناتج بشكل صريح. ليس من الضروري أن يكون الرمز للرمز الذي قدمته موجودًا في الخط الأصلي. المقصود من الرمز الممرَّر هو ربطه بمعرف الرمز المقابل في الخط الناتج. لذلك، القاعدة لمعالجة كل زوج يُمرَّر عبر معلمة القاموس [code, glyph identifier] هي أن يُؤخذ معرف الرمز فقط من الخط الأصلي ثم يُربط بالرمز المقابل في الخط الناتج. يمكن أن يكون ذلك مفيدًا عندما تتعارض بعض الرموز من الخط الأول مع نفس الرموز من الخط الثاني. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | يدمج الخطوط بناءً على قوائم رموز الأحرف الممرَّرة. لإنشاء الخط الناتج المطلوب، ما عليك سوى تمرير رموز الرموز من الخطوط الأصلية التي تريد تضمينها في الخط الناتج. سيتم العثور على الرموز (glyphs) المتعلقة بالرموز الممرَّرة تلقائيًا. على سبيل المثال، إذا أردت تضمين في الخط الناتج رموزًا مرتبطة بالحروف A و B من الخط الأول ورموزًا مرتبطة بالحروف C و D من الخط الثاني، فقط استدعِ هذه الطريقة كما يلي: |

### انظر أيضًا

* namespace [Aspose.Font.TtfHelpers](../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../)


