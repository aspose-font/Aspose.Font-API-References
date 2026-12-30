---
title: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy enum"
linktitle: "CffUpdateStringIndexStrategy"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy enum. CFF String INDEX depolamasına dizelerin nasıl ekleneceğini belirtir. CFF String INDEX'e bir dize eklemeye çalıştığımızda, bu dizenin zaten String INDEX içinde bulunma durumu ortaya çıkabilir. SearchForDuplicates seçeneğini kullanarak, dizenin zaten mevcut olup olmadığını tespit etmek için String INDEX üzerinde arama yapmayı zorlayabiliriz. Bu yaklaşım, String INDEX yapısında yer tasarrufu sağlar, ancak C++'ta dize eklemek için daha fazla zaman gerektirir."
type: docs
weight: 1000
url: /tr/cpp/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enum


String'leri CFF String INDEX depolamasına nasıl ekleyeceğinizi belirtir. CFF String INDEX'e bir string eklemeye çalıştığımızda, bu string'in zaten String INDEX'te mevcut olabileceği bir durum ortaya çıkabilir. [SearchForDuplicates](../) seçeneğini kullanarak, String INDEX'te bu string'in zaten mevcut olup olmadığını tespit etmek için aramayı zorlayabiliriz. Bu yaklaşım, String INDEX yapısındaki alanı tasarruf sağlar, ancak string eklemek için daha fazla zaman gerektirir.

```cpp
enum class CffUpdateStringIndexStrategy
```

### Values

| Name | Value | Açıklama |
| --- | --- | --- |
| SearchForDuplicates | 0 | Eklenecek dize için aramanın, yinelenen eklemeleri önlemek amacıyla String INDEX yapısında yapılması gerektiğini belirtir. |
| AddStringAsIs | 1 | Bir dize eklenirken yinelenen öğeler için hiçbir denetimin yapılmaması gerektiğini belirtir. Bu yaklaşım daha hızlı çalışır, ancak String INDEX için verimsiz bellek kullanımına neden olabilir. |

## Ayrıca Bakınız

* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
