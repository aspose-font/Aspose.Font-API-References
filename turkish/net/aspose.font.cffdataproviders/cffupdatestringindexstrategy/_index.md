---
title: "Enum CffUpdateStringIndexStrategy"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.CffDataProviders.CffUpdateStringIndexStrategy enum. CFF String INDEX depolamasına dize ekleme şeklini belirtir. CFF String INDEX'e bir dize eklemeye çalıştığımızda, bu dizenin zaten String INDEX'te mevcut olabileceği bir durum olabilir. SearchForDuplicates seçeneğini kullanarak, dizenin zaten mevcut olup olmadığını belirlemek için String INDEX üzerinde arama yapmayı zorlayabiliriz. Bu yaklaşım, String INDEX yapısında yer tasarrufu sağlar ancak dize eklemek için daha fazla zaman gerektirir."
type: docs
weight: 70
url: /tr/net/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enumeration

CFF String INDEX depolamasına dizelerin nasıl ekleneceğini belirtir. CFF String INDEX'e bir dize eklemeye çalıştığımızda, bu dizenin zaten String INDEX'te mevcut olabileceği bir durum ortaya çıkabilir. SearchForDuplicates seçeneğini kullanarak, bu dizenin zaten mevcut olup olmadığını tespit etmek için String INDEX üzerinde aramayı zorlayabiliriz. Bu yaklaşım String INDEX yapısında yer tasarrufu sağlar, ancak dizeyi eklemek için daha fazla zaman gerektirir.

```csharp
public enum CffUpdateStringIndexStrategy
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| SearchForDuplicates | `0` | Eklenecek dize için aramanın, yinelenen eklemeleri önlemek amacıyla String INDEX yapısında yapılması gerektiğini belirtir. |
| AddStringAsIs | `1` | Bir dize eklerken yinelenen kontrolünün yapılmaması gerektiğini belirtir. Bu yaklaşım daha hızlı çalışır, ancak String INDEX için verimsiz bellek kullanımına yol açabilir. |

### Ayrıca Bakınız

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


