---
title: "Metered sınıfı"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Metered sınıfı. Ölçülen anahtarı ayarlamak için yöntemler sağlar"
type: docs
weight: 580
url: /tr/net/aspose.font/metered/
---
## Metered class

Ölçülen anahtarı ayarlamak için yöntemler sağlar.

```csharp
public class Metered
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Metered](metered/)() | Bu sınıfın yeni bir örneğini başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [SetMeteredKey](../../aspose.font/metered/setmeteredkey/)(string, string) | Ölçülen ortak ve özel anahtarı ayarlar |
| static [GetConsumptionCredit](../../aspose.font/metered/getconsumptioncredit/)() | Tüketim kredisini alır |
| static [GetConsumptionQuantity](../../aspose.font/metered/getconsumptionquantity/)() | Tüketim dosya boyutunu alır |

## Örnekler

Bu örnekte, ölçülen ortak ve özel anahtarı ayarlamaya çalışılacak

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

bileşen jar dosyası:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ayrıca Bakınız

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


