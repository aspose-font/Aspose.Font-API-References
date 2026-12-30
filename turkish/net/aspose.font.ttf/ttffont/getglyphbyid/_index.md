---
title: "TtfFont.GetGlyphById"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfFont yöntemi. Glifi glyph id ile döndürür. Glyph id, font tipine bağlı olarak bir glif için benzersiz bir sayıdır. TTF Font glyph id, GlyphStringId sınıfının ya da GlyphUInt32Id sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, Post tablosu eşlemesi aracılığıyla TTF Fontlar için desteklenir. CFF Font içinde, glifleri isimle adreslemek için CFF yapıları kullanılır."
type: docs
weight: 180
url: /tr/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Glifi glyph id ile döndürür. Glyph id, font tipine bağlı olarak bir glif için benzersiz bir sayıdır. TTF Font glyph id, ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) sınıfının ya da ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, Post tablosu eşlemesi aracılığıyla TTF Fontlar için desteklenir. CFF Font içinde, glifleri isimle adreslemek için CFF yapıları kullanılır.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| id | GlyphId | Glyph kimliği. |

### Dönüş Değeri

Glif.

### Ayrıca Bakınız

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Glifi glif adıyla döndürür. İsim (string) glif adreslemesi, TTF fontlar için Post tablosu eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | Dize | Glif dize tanımlayıcısı. |

### Dönüş Değeri

Glif.

### Ayrıca Bakınız

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Glifi glif kimliğiyle döndürür.

```csharp
public Glyph GetGlyphById(uint id)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| id | UInt32 | Glif indeksi. |

### Dönüş Değeri

Glif.

### Ayrıca Bakınız

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


