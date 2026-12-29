---
title: "Classe Version16Dot16"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.TtfCommon.Version16Dot16. Rappresenta il tipo di dato Version16Dot16"
type: docs
weight: 1010
url: /it/net/aspose.font.ttfcommon/version16dot16/
---
## Version16Dot16 class

Rappresenta il tipo di dato Version16Dot16

```csharp
public class Version16Dot16 : ICloneable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Version16Dot16](version16dot16/#constructor)() | Costruttore |
| [Version16Dot16](version16dot16/#constructor_1)(ushort, ushort) | Costruttore |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [MajorNumber](../../aspose.font.ttfcommon/version16dot16/majornumber/) { get; set; } | Ottiene o imposta il numero di versione principale. Il valore ha senso solo nella notazione esadecimale, per esempio la versione 0,5 per 'maxp' nei file di font reali è di 4 byte: {0, 0, 80, 0}, che ha la rappresentazione esadecimale 0x00005000. Dopo aver letto questa versione dal file di font, i numeri maggiore e minore per l'oggetto `Version16Dot16` saranno 0 e 20480 rispettivamente. E questi valori in forma esadecimale sono 0x0000 e 0x5000. |
| [MinorNumber](../../aspose.font.ttfcommon/version16dot16/minornumber/) { get; set; } | Ottiene o imposta il numero di versione minore. Il valore ha senso solo nella notazione esadecimale, per esempio la versione 0,5 per 'maxp' nei file di font reali è di 4 byte: {0, 0, 80, 0}, che ha la rappresentazione esadecimale 0x00005000. Dopo aver letto questa versione dal file di font, i numeri maggiore e minore per l'oggetto `Version16Dot16` saranno 0 e 20480 rispettivamente. E questi valori in forma esadecimale sono 0x0000 e 0x5000. |
| [RawBytes](../../aspose.font.ttfcommon/version16dot16/rawbytes/) { get; } | Ottiene tutti i bit grezzi per il numero di versione Version16Dot16 come array di byte di dimensione 4 byte. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| virtual [Clone](../../aspose.font.ttfcommon/version16dot16/clone/)() | Crea una copia dell'oggetto `Version16Dot16`. |
| override [ToString](../../aspose.font.ttfcommon/version16dot16/tostring/)() | Restituisce il valore della versione come stringa formattata. Per esempio \"0.5\", \"1.1\", \"3.0\" ecc. |

### Vedi anche

* namespace [Aspose.Font.TtfCommon](../../aspose.font.ttfcommon/)
* assembly [Aspose.Font](../../)


