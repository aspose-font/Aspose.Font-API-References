---
title: "Sınıf TtfToCffConversionOptions"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Conversion.TtfToCffConversionOptions sınıfı. Bir TrueType fontunun CFF formatına dönüştürülmesi için seçenekleri temsil eder."
type: docs
weight: 180
url: /tr/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

TrueType fontunu CFF formatına dönüştürmek için seçenekleri temsil eder.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | Varsayılan yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | TrueType fontunu CFF'ye dönüştürürken oluşturulan CFF fontunun adını belirtir. Boş bırakılırsa, orijinal TrueType fontunun adı kullanılır. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | TrueType fontunu CFF'ye dönüştürürken bir CID-anahtarlı CFF fontu oluşturulup oluşturulmayacağını belirtir. `true` ise, bir CID-anahtarlı CFF fontu oluşturulur ve orijinal TrueType fontundan en fazla 65.535 glif korunabilir, ancak kodlama bilgisi eklenmez. `false` ise, normal bir CFF fontu oluşturulur ve kodlama bilgisi korunur, ancak kodlanmış glif sayısı 255 ile sınırlıdır. Varsayılan değer true'tur. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Oluşturulan CID-anahtarlı CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini belirtir. Bu değer yalnızca [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) `true` olarak ayarlandığında kullanılır. Varsayılan değer \"Identity\". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Oluşturulan CID-anahtarlı CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini belirtir. Bu değer yalnızca [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) `true` olarak ayarlandığında kullanılır. Varsayılan değer \"Adobe\". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Oluşturulan CID-anahtarlı CFF fontu için ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini belirtir. Bu değer yalnızca [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) `true` olarak ayarlandığında kullanılır. Varsayılan değer 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | TTF'den CFF formatına font dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan strateji. Varsayılan olarak SearchForDuplicates seçeneği kullanılır. |

### Ayrıca Bakınız

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


