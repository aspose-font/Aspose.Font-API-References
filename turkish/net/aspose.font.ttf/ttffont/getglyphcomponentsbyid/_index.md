---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfFont yöntemi. Verilen glif tanımlayıcısına göre bir glif alır ve bu glifin bileşenleriyle verilen glif tanımlayıcıları listesini doldurur. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. TTF Yazı tipi glif kimliği, GlyphStringId sınıfı ya da GlyphUInt32Id sınıfının bir örneği olabilir. İsim dizesi glif adreslemesi, Post tablosu eşlemesi aracılığıyla TTF Yazı tipleri için desteklenir. CFF Yazı tipi içinde, glifleri isimle adreslemek için CFF yapıları kullanılır."
type: docs
weight: 190
url: /tr/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Verilen glif tanımlayıcısına göre bir glif alır ve bu glifin bileşenleriyle verilen glif tanımlayıcıları listesini doldurur. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. TTF Yazı tipi glif kimliği, ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) sınıfının ya da ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. İsim (dize) glif adreslemesi, Post tablosu eşlemesi aracılığıyla TTF Yazı tipleri için desteklenir. CFF Yazı tipi içinde, glifleri isimle adreslemek için CFF yapıları kullanılır.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| id | GlyphId | Glyph kimliği. |
| componentsToPopulate | GlyphIdList | Doldurulacak glif tanımlayıcıları listesi. |

## Açıklamalar

Boş bir componentsToPopulate koleksiyonu, glif bileşenleri kimlik listesini içerecek şekilde geçirilmelidir.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Verilen glif adıyla bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | Dize | Glif adı. |
| componentsToPopulate | GlyphIdList | Doldurulacak glif tanımlayıcıları listesi. |

## Açıklamalar

Boş bir componentsToPopulate koleksiyonu, glif bileşenleri kimlik listesini içerecek şekilde geçirilmelidir.

### Ayrıca Bakınız

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Verilen glif indeksiyle bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| id | UInt32 | Glif indeksi. |
| componentsToPopulate | GlyphIdList | Doldurulacak glif tanımlayıcıları listesi. |

## Açıklamalar

Boş bir componentsToPopulate koleksiyonu, glif bileşenleri kimlik listesini içerecek şekilde geçirilmelidir.

### Ayrıca Bakınız

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


