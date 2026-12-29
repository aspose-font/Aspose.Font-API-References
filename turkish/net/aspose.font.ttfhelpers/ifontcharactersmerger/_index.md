---
title: "Arayüz IFontCharactersMerger"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfHelpers.IFontCharactersMerger arayüzü. TrueType yazı tiplerini birleştirmek için yardımcı işlevselliği bildirir. Parametre olarak verilen font1 yazı tipi birincil olarak kabul edilir. Bu, ölçü birimleri, kodlama yapısı ve diğerleri gibi son birleştirilmiş yazı tipine ilişkin birçok özelliğin bu birincil yazı tipinden alınacağı anlamına gelir."
type: docs
weight: 1030
url: /tr/net/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger interface

TrueType fontlarını birleştirmek için yardımcı işlevselliği bildirir. Parametre olarak verilen font1 fontu birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğerleri gibi son birleştirilmiş fontla ilgili birçok özelliğin bu birincil fonttan alınacağı anlamına gelir.

```csharp
public interface IFontCharactersMerger
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Geçirilen glif listelerine göre yazı tiplerini birleştirir. Geçirilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile birlikte ortaya çıkan yeni yazı tipine ekler. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Bu yöntem sürümü, sonuç yazı tipindeki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glifin kodunun orijinal yazı tipinde bulunması zorunlu değildir. Geçirilen kodun anlamı, sonuç yazı tipindeki ilgili glif tanımlayıcısı ile ilişkilendirileceğidir. Bu nedenle, sözlük parametresi[code, glyph ideitifier] ile geçirilen her çiftin işlenme kuralı, yalnızca glif tanımlayıcısının orijinal yazı tipinden alınması ve ardından sonuç yazı tipinde ilgili kodla bağlanmasıdır. İlk yazı tipindeki bazı kodların ikinci yazı tipindeki aynı kodlarla çakışması durumunda yardımcı olabilir. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Geçirilen karakter kodu listelerine göre yazı tiplerini birleştirir. İstenen sonuç yazı tipini oluşturmak için, sonuç yazı tipine dahil etmek istediğiniz orijinal yazı tiplerinden sembol kodlarını geçirin. Geçirilen kodlarla ilgili glifler otomatik olarak bulunur. Örneğin, ilk yazı tipinden A ve B harflerine, ikinci yazı tipinden C ve D harflerine ait glifleri sonuç yazı tipine dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın: |

### Ayrıca Bakınız

* namespace [Aspose.Font.TtfHelpers](../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../)


