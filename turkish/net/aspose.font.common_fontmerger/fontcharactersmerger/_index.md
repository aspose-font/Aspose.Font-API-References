---
title: "Sınıf FontCharactersMerger"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Common_FontMerger.FontCharactersMerger sınıfı. Farklı tipteki fontları birleştirme işlevselliğini bildirir. Birleştirme işlemi için font çifti gerekir. Bu çiftin bir fontu birincil olarak kabul edilir. Bu, ölçü birimleri, kodlama yapısı ve diğer birçok özelliğin nihai birleştirilmiş font için birincil fonttan alınacağı anlamına gelir. Çiftin diğer ikincil fontu ise yalnızca nihai birleştirilmiş font için glifler sağlar."
type: docs
weight: 150
url: /tr/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

Farklı tipteki fontları birleştirme işlevselliğini bildirir. Birleştirme işlemi için font çifti gerekir. Bu çiftin bir fontu birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğer birçok özelliğin son birleştirilmiş font için birincil fonttan alınacağı anlamına gelir. Çiftin diğer fontu (ikincil) ise yalnızca son birleştirilmiş font için glifler sağlar.

```csharp
public abstract class FontCharactersMerger
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | Birincil fontu alır. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | İkincil fontu alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Geçirilen glif listelerine göre yazı tiplerini birleştirir. Geçirilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile yeni sonuç yazı tipine ekler. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Bu yöntem sürümü, sonuç yazı tipindeki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glifin kodunun orijinal yazı tipinde bulunması zorunlu değildir. Geçirilen kodun anlamı, sonuç yazı tipindeki ilgili glif tanımlayıcısı ile ilişkilendirileceğidir. Bu nedenle, sözlük parametresi[code, glyph ideitifier] ile geçirilen her çiftin işlenme kuralı, yalnızca glif tanımlayıcısının orijinal yazı tipinden alınması ve ardından sonuç yazı tipinde ilgili kodla bağlanmasıdır. İlk yazı tipindeki bazı kodların ikinci yazı tipindeki aynı kodlarla çakışması durumunda yardımcı olabilir. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Geçirilen karakter kodu listelerine göre yazı tiplerini birleştirir. İstenen sonuç yazı tipini oluşturmak için, sonuç yazı tipine dahil etmek istediğiniz orijinal yazı tiplerinden sembol kodlarını geçirin. Geçirilen kodlarla ilgili glifler otomatik olarak bulunur. Örneğin, ilk yazı tipinden A ve B harflerine, ikinci yazı tipinden C ve D harflerine ait glifleri sonuç yazı tipine dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın: |

### Ayrıca Bakınız

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


