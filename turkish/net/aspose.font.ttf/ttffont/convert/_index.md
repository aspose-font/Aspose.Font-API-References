---
title: "TtfFont.Convert"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfFont yöntemi. Yazı tipini başka bir biçime dönüştürür"
type: docs
weight: 160
url: /tr/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Fontu başka bir formata dönüştürür.

```csharp
public override Font Convert(FontType fontType)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | Dönüştürülecek yazı tipi biçim türü. |

### Dönüş Değeri

Yazı tipi yeni biçime dönüştürüldü.

## Açıklamalar

Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

### Ayrıca Bakınız

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Fontu sınırlı karakter kümesiyle başka bir formata dönüştürür

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | Dönüştürülecek yazı tipi biçim türü. |
| limitingCharacterSet | ICollection`1 | Sonuç yazı tipine dahil edilecek glifleri belirleyen karakter kodları koleksiyonu. Glif kümesini kısıtlamadan yazı tipini dönüştürmek için null gönderin. |

### Dönüş Değeri

Yazı tipi yeni biçime dönüştürüldü.

## Açıklamalar

Not: TTF ve CFF yazı tipi türleri artık yalnızca desteklenmektedir.

### Ayrıca Bakınız

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Fontu sınırlı karakter kümesiyle ve belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | Dönüştürülecek yazı tipi biçim türü. |
| limitingCharacterSet | ICollection`1 | Sonuç yazı tipine dahil edilecek glifleri belirleyen karakter kodları koleksiyonu. Glif kümesini kısıtlamadan yazı tipini dönüştürmek için null gönderin. |
| options | ConversionOptions | Dönüştürme sürecini kontrol eden seçenekler. |

### Dönüş Değeri

Mevcutsa, dönüştürülmüş yazı tipini ve ek dönüşüm‑özel bilgileri içeren bir dönüşüm sonucu

### Ayrıca Bakınız

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


