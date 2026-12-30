---
title: "IFontCharactersMerger.MergeFonts"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontCharactersMerger yöntemi. Geçilen glif listelerine göre yazı tiplerini birleştirir. Geçilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile yeni oluşturulan yazı tipine ekler."
type: docs
weight: 10
url: /tr/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Geçirilen glif listelerine göre yazı tiplerini birleştirir. Geçirilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile birlikte ortaya çıkan yeni yazı tipine ekler.

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | İlk yazı tipinden gliflerin listesi |
| font2Glyphs | GlyphId[] | İkinci yazı tipinden gliflerin listesi |
| newFontName | Dize | Sonuç yazı tipi için istenen ad |

### Dönüş Değeri

Birleştirilmiş yazı tipi

### Ayrıca Bakınız

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Geçirilen karakter kodu listelerine göre yazı tiplerini birleştirir. İstenen sonuç yazı tipini oluşturmak için, sonuç yazı tipine dahil etmek istediğiniz orijinal yazı tiplerinden sembol kodlarını geçirin. Geçirilen kodlarla ilgili glifler otomatik olarak bulunur. Örneğin, ilk yazı tipinden A ve B harflerine, ikinci yazı tipinden C ve D harflerine ait glifleri sonuç yazı tipine dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font1CharCodes | UInt32[] | İlk yazı tipinden alınacak kodlar |
| font2CharCodes | UInt32[] | İkinci yazı tipinden alınacak kodlar |
| newFontName | Dize | Sonuç yazı tipi için istenen ad |

### Dönüş Değeri

Birleştirilmiş yazı tipi

### Ayrıca Bakınız

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Bu yöntem sürümü, sonuç yazı tipindeki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glifin kodunun orijinal yazı tipinde bulunması zorunlu değildir. Geçirilen kodun anlamı, sonuç yazı tipindeki ilgili glif tanımlayıcısı ile ilişkilendirileceğidir. Bu nedenle, sözlük parametresi[code, glyph ideitifier] ile geçirilen her çiftin işlenme kuralı, yalnızca glif tanımlayıcısının orijinal yazı tipinden alınması ve ardından sonuç yazı tipinde ilgili kodla bağlanmasıdır. İlk yazı tipindeki bazı kodların ikinci yazı tipindeki aynı kodlarla çakışması durumunda yardımcı olabilir.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font1Dict | IDictionary`2 | İlk yazı tipinden [sembol kodu, glif tanımlayıcısı] çiftlerini içeren sözlük |
| font2Dict | IDictionary`2 | İkinci yazı tipinden [sembol kodu, glif tanımlayıcısı] çiftlerini içeren sözlük |
| newFontName | Dize | Sonuç yazı tipi için istenen ad |

### Dönüş Değeri

Birleştirilmiş yazı tipi

### Ayrıca Bakınız

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


