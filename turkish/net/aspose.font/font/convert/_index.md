---
title: "Font.Convert"
second_title: "Aspose.Font for .NET API Referansı"
description: "Font yöntemi. Fontu başka bir formata dönüştürür"
type: docs
weight: 160
url: /tr/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Fontu başka bir formata dönüştürür.

```csharp
public abstract Font Convert(FontType fontType)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | Dönüştürülecek yazı tipi biçim türü. |

### Dönüş Değeri

Yazı tipi yeni biçime dönüştürüldü.

## Açıklamalar

Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

### Ayrıca Bakınız

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | Dönüştürülecek yazı tipi biçim türü. |
| options | ConversionOptions | Dönüştürme sürecini kontrol eden seçenekler. |

### Dönüş Değeri

Mevcutsa, dönüştürülmüş yazı tipini ve ek dönüşüm‑özel bilgileri içeren bir dönüşüm sonucu.

## Açıklamalar

Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

### Ayrıca Bakınız

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


