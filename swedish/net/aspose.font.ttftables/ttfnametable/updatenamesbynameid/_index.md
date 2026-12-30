---
title: "TtfNameTable.UpdateNamesByNameId"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfNameTable metod. Väljer alla poster som är relaterade till den logiska strängkategorin som specificeras av parametern nameId och uppdaterar strängdata i namnfältet i dessa poster. Fält som är relaterade till plattform platformID, plattformspecifik kodnings-ID och språk Language ID påverkas inte av denna metod. Endast namnsträngdata ersätts med ett nytt namn. Använd denna metod med försiktighet eftersom den kommer att ersätta originalnamn för alla plattformar och språk som är relaterade till nameId. Det kan skapa konflikter i fall där originalnamnen hade olika värden eftersom ersättningsoperationen ändrar alla dessa värden till ett nytt gemensamt. Och detta nya värde kan ha en logisk inkonsekvens med vissa plattformar och språk. Denna metod är användbar i fall där originalnamnet har en enda representation för alla plattformar och språk, till exempel när namnsträngdata är på engelska."
type: docs
weight: 100
url: /sv/net/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable.UpdateNamesByNameId method

Väljer alla poster som är relaterade till den logiska strängkategorin, specificerad av parametern nameId, och uppdaterar namn‑fältet (strängdata) i dessa poster. Fält som är relaterade till plattform (platformID, Platform-specific encoding ID) och språk (Language ID) påverkas inte av den här metoden. Endast namn‑strängdata ersätts med ett nytt namn. Använd denna metod med försiktighet, eftersom den kommer att ersätta de ursprungliga namnen för alla plattformar och språk som är relaterade till nameId. Det kan skapa konflikter i fall där de ursprungliga namnen hade olika värden, eftersom ersättningsoperationen ändrar alla dessa värden till ett nytt gemensamt. Och detta nya värde kan ha en logisk inkonsekvens med vissa plattformar och språk. Metoden är användbar i fall där det ursprungliga namnet har en enda representation för alla plattformar och språk, till exempel när namn‑strängdata är på engelska.

```csharp
public void UpdateNamesByNameId(NameId nameId, string newName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| nameId | NameId | Namnidentifierare, logisk strängkategori, specificerad av [`NameId`](../../ttfnametable.nameid/) enumeration |
| newName | Sträng | Nytt namn eller ny strängdata |

### Se även

* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


