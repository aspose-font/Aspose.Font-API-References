---
title: "Klasse FileSystemStreamSource"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Sources.FileSystemStreamSource Klasse. Stellt eine Stream-Quelle basierend auf dem Dateisystem dar"
type: docs
weight: 760
url: /de/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

Stellt eine Stream‑Quelle dar, die auf dem Dateisystem basiert.

```csharp
public class FileSystemStreamSource : StreamSource
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | Initialisiert ein neues `FileSystemStreamSource`-Objekt. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | Liest oder setzt den Dateinamen. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Liest oder setzt den Versatz innerhalb der Quelle. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | Klonet das FileSystemStreamSource-Objekt. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | Gibt den Font-Datei-Stream zurück. Vergessen Sie nicht, den Stream nach der Verwendung zu schließen. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Die Ableitungen können verhindern, dass der Stream geschlossen wird. Gibt true zurück, wenn die Stream-Quelle möchte, dass der Stream nach der Verwendung geschlossen wird. Andernfalls gibt false zurück. |

### Siehe auch

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


