---
title: "IFontEncoding.DecodeToGidParameterized"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontEncoding yöntemi. Parametreli çözümleme yöntemi. Bazı yazı tipi türleri birden fazla kodlama algoritması/haritasına sahip olabilir. Bu nedenle IEncodingParameters arayüzü, somut yazı tipi kodlama parametreleri oluşturmak için kullanılır."
type: docs
weight: 20
url: /tr/net/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding.DecodeToGidParameterized method

Parametreli çözümleme yöntemi. Bazı yazı tipi türleri birden fazla kodlama algoritması/haritasına sahip olabilir. Bu nedenle, [`IEncodingParameters`](../../iencodingparameters/) arayüzü, somut yazı tipi kodlama parametreleri oluşturmak için kullanılır.

```csharp
public GlyphId DecodeToGidParameterized(IEncodingParameters parameters, uint charCode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parameters | IEncodingParameters | [`IEncodingParameters`](../../iencodingparameters/) arayüzünün uygulanması. |
| charCode | UInt32 | Glyph tanımlayıcısını elde etmek için karakter kodu. |

### Dönüş Değeri

Geçilen karakter koduyla ilgili glif tanımlayıcısı.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IEncodingParameters](../../iencodingparameters/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


