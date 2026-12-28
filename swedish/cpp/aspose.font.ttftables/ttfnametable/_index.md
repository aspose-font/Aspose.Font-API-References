---
title: "Aspose::Font::TtfTables::TtfNameTable class"
linktitle: "TtfNameTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfNameTable class. Representerar \"name\"-tabellen i TTF Font-filen i C++."
type: docs
weight: 1300
url: /sv/cpp/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class


Representerar "name"-tabellen i TTF [Font](../../aspose.font/font/)‑filen.

```cpp
class TtfNameTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [NameRecord](./namerecord/)
## Enums

| Enum | Beskrivning |
| --- | --- |
| [MacLanguageId](./maclanguageid/) | Macintosh-plattformens språk‑id‑enumeration. |
| [MacPlatformSpecificId](./macplatformspecificid/) | Representerar Macintosh-plattformens PlatformSpecificId‑enumeration. |
| [MSLanguageId](./mslanguageid/) | Microsoft-plattformens språk‑id‑enumeration. |
| [MSPlatformSpecificId](./msplatformspecificid/) | Representerar Microsoft-plattformens PlatformSpecificId‑enumeration. |
| [NameId](./nameid/) | Representerar [NameId](./nameid/). |
| [PlatformId](./platformid/) | Representerar [PlatformId](./platformid/)‑enumeration. |
| [UnicodePlatformSpecificId](./unicodeplatformspecificid/) | Representerar unicode-plattformsspecifik enumeration. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AddMultiLanguageNames](./addmultilanguagenames/)(const System::SharedPtr\<MultiLanguageString\>\&, TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId) | Extraherar alla flerspråkiga strängar från det överförda *mlNames*-objektet och skapar motsvarande [NameRecord](./namerecord/)-struktur för varje extraherad sträng med hjälp av de överförda parametrarna *platformId*, *platformSpecificId* och *nameId*. Värdet för fältet languageID extraheras från *mlNames*-objektet. Den nyss skapade posten läggs till i tabellen. Om en post som matchar den nyss skapade enligt fälten platformID, platformSpecificID, nameID och langugeId hittas, kommer den nyss skapade posten inte att läggas till och endast strängdata kommer att uppdateras för den befintliga posten. |
| [AddName](./addname/)(TtfNameTable::NameId, TtfNameTable::PlatformId, int32_t, int32_t, const System::String\&) | Lägger till en post i tabellen. Strängdatakategori som ska läggas till anges av *name* parameter. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId) | Raderar alla poster som är relaterade till de överförda parametrarna. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t) | Raderar alla poster som är relaterade till den angivna plattformen. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId, uint16_t) | Raderar post(er) som är relaterade till de angivna parametrarna. |
| [DeleteRecordsByNameId](./deleterecordsbynameid/)(TtfNameTable::NameId) | Raderar alla poster som är relaterade till den överförda nameId‑parametern. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
| [GetAllNameRecords](./getallnamerecords/)() | Returnerar alla [NameRecord](./namerecord/) strukturer från tabellen. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId) | Returnerar ett namn med nameId. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId, TtfNameTable::PlatformId) | Returnerar ett namn med nameId med hjälp av den överförda plattformsidentifieraren. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId, TtfNameTable::PlatformId, uint16_t) | Returnerar ett namn som ett objekt av typen [MultiLanguageString](../../aspose.font/multilanguagestring/). Metoden samlar alla [NameRecord](./namerecord/) strukturer som överensstämmer med de överförda parametrarna nameId, platformId och platformSpecificId och bygger sedan det resulterande objektet baserat på denna strukturlista. |
| [GetNameById](./getnamebyid/)(TtfNameTable::NameId) | Returnerar ett namn med nameId om det hittas, annars null. |
| [GetNameRecordsByNameId](./getnamerecordsbynameid/)(TtfNameTable::NameId) | Returnerar alla [NameRecord](./namerecord/) strukturer där fältet [NameId](./nameid/) är lika med det överförda *nameId* värdet. Om inga poster hittas returneras en tom array. |
| [UpdateName](./updatename/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId, uint16_t, const System::String\&) | Uppdaterar namn i post(er) som är relaterade till den angivna plattformen (kombinationen av platformId och platformSpecificId), kategori (nameId) och språk (languageId). |
| [UpdateNamesByNameId](./updatenamesbynameid/)(TtfNameTable::NameId, const System::String\&) | Väljer alla poster som är relaterade till den logiska strängkategorin, specificerad av parametern nameId, och uppdaterar namnfältet (strängdata) i dessa poster. Fält relaterade till plattform (platformID, Platform-specific encoding ID) och språk (Language ID) påverkas inte av denna metod. Endast namnsträngdata ersätts med ett nytt namn. Använd denna metod med försiktighet, eftersom den kommer att ersätta originalnamnen för alla plattformar och språk som är relaterade till nameId. Det kan skapa konflikter i fall där originalnamnen hade olika värden, eftersom ersättningsoperationen ändrar alla dessa värden till ett enda nytt. Och detta nya värde kan ha en logisk inkonsekvens med vissa plattformar och språk. Metoden är användbar i fall där originalnamnet har en enda representation för alla plattformar och språk, till exempel när namnsträngdata är på engelska. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
