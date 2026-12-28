---
title: "Classe FileSystemStreamSource"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Aspose.Font.Sources.FileSystemStreamSource class. Rappresenta una sorgente di stream basata sul file system"
type: docs
weight: 760
url: /it/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

Rappresenta una sorgente di stream basata sul file system.

```csharp
public class FileSystemStreamSource : StreamSource
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | Inizializza un nuovo oggetto `FileSystemStreamSource`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | Ottiene o imposta il nome del file. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Ottiene o imposta l'offset all'interno della sorgente. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | Clona l'oggetto FileSystemStreamSource. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | Restituisce lo stream del file di carattere. Non dimenticare di chiudere lo stream dopo l'uso. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Le classi derivate possono impedire la chiusura dello stream. Restituisce true se la sorgente stream desidera che lo stream venga chiuso dopo l'uso. Altrimenti restituisce false. |

### Vedi anche

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


