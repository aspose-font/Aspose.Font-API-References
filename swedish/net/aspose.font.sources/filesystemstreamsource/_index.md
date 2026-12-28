---
title: "Klass FileSystemStreamSource"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Sources.FileSystemStreamSource-klass. Representerar en strömkälla baserad på filsystemet"
type: docs
weight: 760
url: /sv/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

Representerar en strömkälla baserad på filsystem.

```csharp
public class FileSystemStreamSource : StreamSource
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | Initierar ett nytt `FileSystemStreamSource`-objekt. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | Hämtar eller anger filnamn. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Hämtar eller anger förskjutning inom källan. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | Klonar FileSystemStreamSource-objektet. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | Returnerar teckensnittsfilsström. Glöm inte att stänga strömmen efter användning. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Avledda klasser kan förhindra att strömmen stängs. Returnerar true om strömkällan vill att strömmen ska stängas efter användning. Returnerar annars false. |

### Se även

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


