---
title: "Enum TtfNameTable.NameId"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfNameTableNameId‑enum. Representerar NameId"
type: docs
weight: 1270
url: /sv/net/aspose.font.ttftables/ttfnametable.nameid/
---
## TtfNameTable.NameId enumeration

Representerar NameId.

```csharp
public enum NameId : ushort
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| CopyrightNotice | `0` | 0 Upphovsrättsmeddelande. |
| FontFamily | `1` | 1 Typsnittsfamilj. Denna sträng är typsnittsfamiljens namn som användaren ser på Macintosh-plattformar. |
| FontSubfamily | `2` | 2 Typsnittssubfamilj. Denna sträng är typsnittsfamiljen som användaren ser på Macintosh-plattformar. |
| UniqueFontId | `3` | 3 Unik subfamiljeidentifiering (Apple-spec). 3 Unik typsnittidentifierare (MS-spec). |
| FullName | `4` | 4 Fullständigt namn på typsnittet. |
| Version | `5` | 5 Version av namntabellen. |
| PostScriptName | `6` | 6 PostScript-namn för typsnittet. Obs: Ett typsnitt kan bara ha ett PostScript-namn och det namnet måste vara ASCII. |
| TrademarkNotice | `7` | 7 Varumärkesmeddelande. |
| ManufacturerName | `8` | 8 Tillverkarens namn. |
| DesignerName | `9` | 9 Designer; namnet på designern av typsnittet. |
| Description | `10` | 10 Beskrivning; beskrivning av typsnittet. Kan innehålla revisionsinformation, användningsrekommendationer, historik, funktioner osv. |
| UrlVendor | `11` | 11 URL till typsnittstillverkaren (med protokoll, t.ex. http://, ftp://). Om ett unikt serienummer är inbäddat i URL:en kan det användas för att registrera typsnittet. |
| UrlDesigner | `12` | 12 URL till typsnittsdesignern (med protokoll, t.ex. http://, ftp://) |
| LicenseDescription | `13` | 13 Licensbeskrivning; beskrivning av hur typsnittet får användas lagligt, eller olika exempel på scenarier för licensierad användning. Detta fält bör skrivas på klartext, inte juridiskt språk. |
| LicenseInfoUrl | `14` | 14 URL för licensinformation, där ytterligare licensinformation kan hittas. |
| PreferredFamily | `16` | 15 Reserverad 16 Föredragen familj (endast Windows); I Windows visas familjenamnet i typsnittmenyn; subfamiljenamnet presenteras som stilnamn. Av historiska skäl har typsnittsfamiljer innehållit högst fyra stilar, men typsnittsdesigners kan gruppera fler än fyra typsnitt i en enda familj. ID:n för föredragen familj och föredragen subfamilj låter typsnittsdesigners inkludera de föredragna familje-/subfamiljegrupperingarna. Dessa ID finns endast om de skiljer sig från ID:n 1 och 2. |
| PreferredSubfamily | `17` | 17 Föredragen subfamilj (endast Windows); I Windows visas familjenamnet i typsnittmenyn; subfamiljenamnet presenteras som stilnamn. Av historiska skäl har typsnittsfamiljer innehållit högst fyra stilar, men typsnittsdesigners kan gruppera fler än fyra typsnitt i en enda familj. ID:n för föredragen familj och föredragen subfamilj låter typsnittsdesigners inkludera de föredragna familje-/subfamiljegrupperingarna. Dessa ID finns endast om de skiljer sig från ID:n 1 och 2. |
| CompatibleFull | `18` | 18 Kompatibel full (endast Macintosh); På Macintosh konstrueras menynamnet med hjälp av typsnittresursen. Detta matchar vanligtvis det fullständiga namnet. Om du vill att typsnittets namn ska visas annorlunda än det fullständiga namnet kan du infoga det kompatibla fullständiga namnet i ID 18. Detta namn används inte av själva Mac OS, men kan användas av programutvecklare (t.ex. Adobe). |
| SampleText | `19` | 19 Exempeltext. Detta kan vara typsnittets namn, eller någon annan text som designern anser vara den bästa exempeltexten för att visa hur typsnittet ser ut. |
| PostScriptCID | `20` | Dess närvaro i ett typsnitt betyder att nameID 6 innehåller ett PostScript-typsnittsnamn som är avsett att användas med ”composefont”-anropet för att aktivera typsnittet i en PostScript-tolk. |
| WwsFamilyName | `21` | Används för att tillhandahålla ett WWS‑konformt familjenamn om posterna för ID:n 16 och 17 inte följer WWS-modellen. |
| WwsSubfamilyName | `22` | Används tillsammans med ID 21, detta ID tillhandahåller ett WWS‑konformt subfamiljenamn (som endast återspeglar vikt-, bredd- och lutningsattribut) om posterna för ID:n 16 och 17 inte följer WWS-modellen. |
| LightBackground | `23` | Detta ID, om det används i CPAL-tabellens Palette Labels Array, anger att den motsvarande färgpaletten i CPAL-tabellen är lämplig att använda med teckensnittet när det visas på en ljus bakgrund såsom vit |
| DarkBackground | `24` | Detta ID, om det används i CPAL-tabellens Palette Labels Array, anger att den motsvarande färgpaletten i CPAL-tabellen är lämplig att använda med teckensnittet när det visas på en mörk bakgrund såsom svart |
| VariationsPostScriptNamePrefix | `25` | Om den finns i ett variabelt teckensnitt kan den användas som familjeprefix i algoritmen för PostScript Name Generation for Variation Fonts |

### Se även

* class [TtfNameTable](../ttfnametable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


