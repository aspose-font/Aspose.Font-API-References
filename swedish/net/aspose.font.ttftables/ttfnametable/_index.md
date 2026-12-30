---
title: "Klass TtfNameTable"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfNameTable-klass. Representerar namntabellen i TTF‑teckensnittsfilen"
type: docs
weight: 1220
url: /sv/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

Representerar "name"-tabellen i TTF-typsnittsfilen.

```csharp
public class TtfNameTable : TtfTableBase
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Hämtar förskjutning från början av sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referens till TTF-tabellarkiv. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Hämtar tabelltagg. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Extraherar alla flerspråkiga strängar från det överförda *mlNames*-objektet och skapar motsvarande NameRecord‑struktur för varje extraherad sträng med de överförda parametrarna *platformId*, *platformSpecificId* och *nameId*. Värdet för fältet languageID extraheras från *mlNames*-objektet. Den nyss skapade posten läggs till i tabellen. Om en post som matchar den nyss skapade enligt fälten platformID, platformSpecificID, nameID och langugeId hittas, kommer den nyss skapade posten inte att läggas till och endast strängdata uppdateras för den befintliga posten. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Lägger till en post i tabellen. Strängdatakategorin som ska läggas till specificeras av parametern *name*. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Raderar alla poster som är relaterade till den angivna plattformen |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Raderar alla poster som är relaterade till de överförda parametrarna |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Raderar post(er) som är relaterade till de specificerade parametrarna |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Raderar alla poster som är relaterade till den överförda nameId‑parametern |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Returnerar alla [`NameRecord`](../ttfnametable.namerecord/)‑strukturer från tabellen |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | Returnerar ett namn enligt nameId. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Returnerar ett namn enligt nameId med den överförda plattformsidentifieraren. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Returnerar ett namn som objekt av typen [`MultiLanguageString`](../../aspose.font/multilanguagestring/). Metoden samlar alla NameRecord‑strukturer som matchar de överförda parametrarna nameId, platformId och platformSpecificId och bygger sedan ett resulterande objekt baserat på denna strukturlista. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Returnerar ett namn enligt nameId om det hittas, annars null |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | Returnerar alla [`NameRecord`](../ttfnametable.namerecord/)‑strukturer där NameId‑fältet är lika med det överförda *nameId*-värdet. Om inga poster hittas returneras en tom array. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Uppdaterar namn i post(er) som är relaterade till den specificerade plattformen (kombinationen av platformId och platformSpecificId), kategori (nameId) och språk (languageId). |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Väljer alla poster som är relaterade till den logiska strängkategorin, specificerad av parametern nameId, och uppdaterar namn‑fältet (strängdata) i dessa poster. Fält som är relaterade till plattform (platformID, Platform-specific encoding ID) och språk (Language ID) påverkas inte av den här metoden. Endast namn‑strängdata ersätts med ett nytt namn. Använd denna metod med försiktighet, eftersom den kommer att ersätta de ursprungliga namnen för alla plattformar och språk som är relaterade till nameId. Det kan skapa konflikter i fall där de ursprungliga namnen hade olika värden, eftersom ersättningsoperationen ändrar alla dessa värden till ett nytt gemensamt. Och detta nya värde kan ha en logisk inkonsekvens med vissa plattformar och språk. Metoden är användbar i fall där det ursprungliga namnet har en enda representation för alla plattformar och språk, till exempel när namn‑strängdata är på engelska. |

## Övriga medlemmar

| Namn | Beskrivning |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Macintosh-plattformens språk‑id uppräkning. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Representerar Macintosh-plattformens PlatformSpecificId‑enumeration. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Microsoft-plattformens språk‑ID‑enumeration. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Representerar Microsoft-plattformens PlatformSpecificId-uppräkning. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | Representerar NameId. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | Representerar NameRecord‑struktur för 'name'-tabellen |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | Representerar PlatformId‑enumerationen. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Representerar unicode-plattformspecifik enumeration. |

### Se även

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


