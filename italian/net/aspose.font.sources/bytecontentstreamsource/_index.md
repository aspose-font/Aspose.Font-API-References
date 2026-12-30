---
title: "Classe ByteContentStreamSource"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Sources.ByteContentStreamSource. Rappresenta una sorgente stream basata su un content stream."
type: docs
weight: 750
url: /it/net/aspose.font.sources/bytecontentstreamsource/
---
## ByteContentStreamSource class

Rappresenta una sorgente di stream basata su stream di contenuto.

```csharp
public class ByteContentStreamSource : StreamSource
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ByteContentStreamSource](bytecontentstreamsource/)(byte[]) | Inizializza un nuovo oggetto `ByteContentStreamSource`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Ottiene o imposta l'offset all'interno della sorgente. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../aspose.font.sources/bytecontentstreamsource/clone/)() | Clona l'oggetto ByteContentStreamSource. |
| override [GetFontStream](../../aspose.font.sources/bytecontentstreamsource/getfontstream/)() | Restituisce lo stream del file di carattere. Non dimenticare di chiudere lo stream dopo l'uso. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Le classi derivate possono impedire la chiusura dello stream. Restituisce true se la sorgente stream desidera che lo stream venga chiuso dopo l'uso. Altrimenti restituisce false. |

### Vedi anche

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


