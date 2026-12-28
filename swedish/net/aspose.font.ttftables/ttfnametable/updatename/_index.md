---
title: "TtfNameTable.UpdateName"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfNameTable-metod. Uppdaterar namn i poster som är relaterade till den angivna plattforms‑kombinationen av platformId och platformSpecificId, kategori nameId och språk languageId."
type: docs
weight: 90
url: /sv/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Uppdaterar namn i post(er) som är relaterade till den specificerade plattformen (kombinationen av platformId och platformSpecificId), kategori (nameId) och språk (languageId).

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| platformId | PlatformId | Plattformsidentifierare |
| platformSpecificId | UInt16 | Plattformspecifik kodningsidentifierare |
| nameId | NameId | Namnidentifierare, logisk strängkategori, specificerad av [`NameId`](../../ttfnametable.nameid/) enumeration |
| languageId | UInt16 | Språkidentifierare |
| newName | Sträng | Nytt namn eller ny strängdata |

### Se även

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


