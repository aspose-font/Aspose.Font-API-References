---
title: "TtfNameTable.AddName"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfNameTable metod. Lägger till en post i tabellen. Strängdatakategori som ska läggas till specificeras av parametern name"
type: docs
weight: 20
url: /sv/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Lägger till en post i tabellen. Strängdatakategorin som ska läggas till specificeras av parametern *name*.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| nameId | NameId | Namnidentifierare, logisk strängkategori, specificerad av [`NameId`](../../ttfnametable.nameid/) enumeration |
| platformId | PlatformId | Plattformsidentifierare |
| platformSpecificId | Int32 | Plattformspecifik kodningsidentifierare. Använd gärna värde från någon av följande enumerationer – [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). Vilken enumeration som ska användas bestäms av kontext (*platformId* parameter) |
| languageId | Int32 | Språkidentifierare. Använd gärna värde från [`MSLanguageId`](../../ttfnametable.mslanguageid/) eller [`MacLanguageId`](../../ttfnametable.maclanguageid/) enumerationer beroende på kontext, definierad av *platformId* parameter. |
| name | Sträng | Faktisk strängdata |

### Se även

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


