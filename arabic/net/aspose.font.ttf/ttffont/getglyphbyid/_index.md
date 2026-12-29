---
title: "TtfFont.GetGlyphById"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة TtfFont. تُرجِع الحرف حسب معرّف الحرف. معرّف الحرف هو رقم فريد لحرف يعتمد على نوع الخط. يمكن أن يكون معرّف حرف خط TTF مثالًا من الفئة GlyphStringId أو الفئة GlyphUInt32Id. يتم دعم عنونة الحروف بالسلسلة الاسمية للخطوط TTF عبر تخطيط جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لعناوين الحروف بالاسم."
type: docs
weight: 180
url: /ar/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

تُرجِع الحرف حسب معرّف الحرف. معرّف الحرف هو رقم فريد لحرف يعتمد على نوع الخط. يمكن أن يكون معرّف حرف خط TTF مثالًا من الفئة ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) أو الفئة ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)). يتم دعم عنونة الحروف (سلسلة) بالاسم للخطوط TTF عبر تخطيط جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لعناوين الحروف بالاسم.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| معرف | GlyphId | معرف الحرف. |

### قيمة الإرجاع

حرف.

### انظر أيضًا

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

يعيد glyph حسب اسم glyph. يتم دعم عنونة glyph بالاسم (string) لخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF، تُستخدم هياكل CFF لعنونة glyphs بالاسم.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| glyphName | سلسلة | معرّف سلسلة الحرف. |

### قيمة الإرجاع

حرف.

### انظر أيضًا

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

يعيد glyph حسب معرّف glyph.

```csharp
public Glyph GetGlyphById(uint id)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| معرف | UInt32 | فهرس الحرف. |

### قيمة الإرجاع

حرف.

### انظر أيضًا

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


