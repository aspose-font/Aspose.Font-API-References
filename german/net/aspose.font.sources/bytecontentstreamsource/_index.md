---
title: "Klasse ByteContentStreamSource"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Sources.ByteContentStreamSource-Klasse. Stellt eine Stream-Quelle basierend auf einem Inhalts-Stream dar"
type: docs
weight: 750
url: /de/net/aspose.font.sources/bytecontentstreamsource/
---
## ByteContentStreamSource class

Stellt eine Stream‑Quelle dar, die auf einem Content‑Stream basiert.

```csharp
public class ByteContentStreamSource : StreamSource
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [ByteContentStreamSource](bytecontentstreamsource/)(byte[]) | Initialisiert ein neues `ByteContentStreamSource`-Objekt. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Liest oder setzt den Versatz innerhalb der Quelle. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../aspose.font.sources/bytecontentstreamsource/clone/)() | Klont das ByteContentStreamSource-Objekt. |
| override [GetFontStream](../../aspose.font.sources/bytecontentstreamsource/getfontstream/)() | Gibt den Font-Datei-Stream zurück. Vergessen Sie nicht, den Stream nach der Verwendung zu schließen. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Die Ableitungen können verhindern, dass der Stream geschlossen wird. Gibt true zurück, wenn die Stream-Quelle möchte, dass der Stream nach der Verwendung geschlossen wird. Andernfalls gibt false zurück. |

### Siehe auch

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


