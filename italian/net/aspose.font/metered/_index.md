---
title: "Classe Metered"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Metered. Fornisce metodi per impostare la chiave metered."
type: docs
weight: 580
url: /it/net/aspose.font/metered/
---
## Metered class

Fornisce metodi per impostare la chiave a consumo.

```csharp
public class Metered
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Metered](metered/)() | Inizializza una nuova istanza di questa classe. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [SetMeteredKey](../../aspose.font/metered/setmeteredkey/)(string, string) | Imposta la chiave pubblica e privata a consumo |
| static [GetConsumptionCredit](../../aspose.font/metered/getconsumptioncredit/)() | Ottiene il credito di consumo |
| static [GetConsumptionQuantity](../../aspose.font/metered/getconsumptionquantity/)() | Ottiene la dimensione del file di consumo |

## Esempi

In questo esempio, verrà tentato di impostare la chiave pubblica e privata a consumo

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

il file jar del componente:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Vedi anche

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


