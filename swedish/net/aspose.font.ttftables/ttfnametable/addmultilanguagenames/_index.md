---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfNameTable-metod. Extraherar alla flerspråkiga strängar från det överförda mlNames-objektet och skapar motsvarande NameRecord-struktur för varje extraherad sträng med hjälp av de överförda parametrarna platformId, platformSpecificId och nameId. Värdet för fältet languageID extraheras från mlNames-objektet. Den nyss skapade posten läggs till i tabellen. Om en post som överensstämmer med den nyss skapade baserat på fälten platformID, platformSpecificID, nameID och langugeId hittas, kommer den nyss skapade posten inte att läggas till och endast strängdata kommer att uppdateras för den befintliga posten."
type: docs
weight: 10
url: /sv/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Extraherar alla flerspråkiga strängar från det överförda *mlNames*-objektet och skapar motsvarande NameRecord‑struktur för varje extraherad sträng med de överförda parametrarna *platformId*, *platformSpecificId* och *nameId*. Värdet för fältet languageID extraheras från *mlNames*-objektet. Den nyss skapade posten läggs till i tabellen. Om en post som matchar den nyss skapade enligt fälten platformID, platformSpecificID, nameID och langugeId hittas, kommer den nyss skapade posten inte att läggas till och endast strängdata uppdateras för den befintliga posten.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| mlNames | MultiLanguageString | Flerspråkig sträng |
| platformId | PlatformId | Plattformsidentifierare |
| platformSpecificId | UInt16 | Plattformspecifik kodningsidentifierare |
| nameId | NameId | Namnidentifierare, logisk strängkategori, specificerad av [`NameId`](../../ttfnametable.nameid/) enumeration |

### Se även

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


