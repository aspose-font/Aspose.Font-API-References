---
title: "Класс Metered"
second_title: "Справочник API Aspose.Font для .NET"
description: "Aspose.Font.Metered class. Предоставляет методы для установки метрированного ключа"
type: docs
weight: 580
url: /ru/net/aspose.font/metered/
---
## Metered class

Предоставляет методы для установки измеряемого ключа.

```csharp
public class Metered
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metered](metered/)() | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [SetMeteredKey](../../aspose.font/metered/setmeteredkey/)(string, string) | Устанавливает измеряемый публичный и приватный ключ |
| static [GetConsumptionCredit](../../aspose.font/metered/getconsumptioncredit/)() | Получает кредит потребления |
| static [GetConsumptionQuantity](../../aspose.font/metered/getconsumptionquantity/)() | Получает размер файла потребления |

## Примеры

В этом примере будет предпринята попытка установить измеряемый публичный и приватный ключ

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

файл jar компонента:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### См. также

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


