---
title: "FontCharactersMerger.MergeFonts"
second_title: "Aspose.Font for .NET API Referansı"
description: "FontCharactersMerger yöntemi. Verilen glif listelerine göre yazı tiplerini birleştirir. Her verilen glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile birlikte sonuç yeni yazı tipine ekler."
type: docs
weight: 30
url: /tr/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Geçirilen glif listelerine göre yazı tiplerini birleştirir. Geçirilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile yeni sonuç yazı tipine ekler.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | Ana yazı tipinden alınacak gliflerin listesi |
| secondaryFontGlyphs | GlyphId[] | İkincil yazı tipinden alınacak gliflerin listesi |
| newFontName | Dize | Sonuç yazı tipi için istenen ad |

### Dönüş Değeri

Birleştirilmiş yazı tipi

### Ayrıca Bakınız

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Geçirilen karakter kodu listelerine göre yazı tiplerini birleştirir. İstenen sonuç yazı tipini oluşturmak için, sonuç yazı tipine dahil etmek istediğiniz orijinal yazı tiplerinden sembol kodlarını geçirin. Geçirilen kodlarla ilgili glifler otomatik olarak bulunur. Örneğin, ilk yazı tipinden A ve B harflerine, ikinci yazı tipinden C ve D harflerine ait glifleri sonuç yazı tipine dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | Birincil yazı tipinden alınacak kodlar |
| secondaryFontCharCodes | UInt32[] | İkincil yazı tipinden alınacak kodlar |
| newFontName | Dize | Sonuç yazı tipi için istenen ad |

### Dönüş Değeri

Birleştirilmiş yazı tipi

### Ayrıca Bakınız

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Bu yöntem sürümü, sonuç yazı tipindeki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glifin kodunun orijinal yazı tipinde bulunması zorunlu değildir. Geçirilen kodun anlamı, sonuç yazı tipindeki ilgili glif tanımlayıcısı ile ilişkilendirileceğidir. Bu nedenle, sözlük parametresi[code, glyph ideitifier] ile geçirilen her çiftin işlenme kuralı, yalnızca glif tanımlayıcısının orijinal yazı tipinden alınması ve ardından sonuç yazı tipinde ilgili kodla bağlanmasıdır. İlk yazı tipindeki bazı kodların ikinci yazı tipindeki aynı kodlarla çakışması durumunda yardımcı olabilir.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | Birincil yazı tipinden [sembol kodu, glif tanımlayıcısı] çiftleri içeren sözlük |
| secondaryFontDict | IDictionary`2 | İkincil yazı tipinden [sembol kodu, glif tanımlayıcısı] çiftleri içeren sözlük |
| newFontName | Dize | Sonuç yazı tipi için istenen ad |

### Dönüş Değeri

Birleştirilmiş yazı tipi

### Ayrıca Bakınız

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


