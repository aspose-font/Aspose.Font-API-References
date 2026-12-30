---
title: "Aspose::Font::TtfTables::TtfNameTable::NameId enum"
linktitle: "NameId"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfNameTable::NameId enum. Representerar NameId i C++."
type: docs
weight: 1600
url: /sv/cpp/aspose.font.ttftables/ttfnametable/nameid/
---
## NameId enum


Representerar [NameId](./).

```cpp
enum class NameId : uint16_t
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| CopyrightNotice | 0 | 0 Upphovsrättsmeddelande. |
| FontFamily | 1 | 1 [Font](../../../aspose.font/font/) Familj. Denna sträng är [Font](../../../aspose.font/font/) familjenamnet som användaren ser på Macintosh‑plattformar. |
| FontSubfamily | 2 | 2 [Font](../../../aspose.font/font/) Underfamilj. Denna sträng är [Font](../../../aspose.font/font/) familjen som användaren ser på Macintosh‑plattformar. |
| UniqueFontId | 3 | 3 Unik underfamiljsidentifiering (Apple‑spec). 3 Unik [Font](../../../aspose.font/font/) identifierare (MS‑spec). |
| FullName | 4 | 4 Fullständigt namn på [Font](../../../aspose.font/font/). |
| Version | 5 | 5 Version av namntabellen. |
| PostScriptName | 6 | 6 PostScript‑namn på [Font](../../../aspose.font/font/). Obs: En [Font](../../../aspose.font/font/) kan bara ha ett PostScript‑namn och det namnet måste vara ASCII. |
| TrademarkNotice | 7 | 7 Varumärkesmeddelande. |
| ManufacturerName | 8 | 8 Tillverkarens namn. |
| DesignerName | 9 | 9 Designer; namn på designern av typsnittet. |
| Beskrivning | 10 | 10 Beskrivning; beskrivning av typsnittet. Kan innehålla revisionsinformation, användningsrekommendationer, historik, funktioner med mera. |
| UrlVendor | 11 | 11 URL till [Font](../../../aspose.font/font/)‑leverantören (med protokoll, t.ex. [http://](http://), [ftp://](ftp://)). Om ett unikt serienummer är inbäddat i URL:en kan det användas för att registrera [Font](../../../aspose.font/font/). |
| UrlDesigner | 12 | 12 URL till [Font](../../../aspose.font/font/)‑designern (med protokoll, t.ex. [http://](http://), [ftp://](ftp://)) |
| LicenseDescription | 13 | 13 [License](../../../aspose.font/license/) beskrivning; beskrivning av hur [Font](../../../aspose.font/font/) får användas lagligt, eller olika exempel på scenarier för licensierad användning. Detta fält bör skrivas på klartext, inte i juridiskt språk. |
| LicenseInfoUrl | 14 | 14 [License](../../../aspose.font/license/) informations‑URL, där ytterligare licensinformation kan hittas. |
| PreferredFamily | 16 | 15 Reserverad 16 Föredragen familj (endast Windows); I Windows visas familjenamnet i [Font](../../../aspose.font/font/)‑menyn; underfamiljenamnet visas som stilnamn. Av historiska skäl har [Font](../../../aspose.font/font/)‑familjer innehållit högst fyra stilar, men [Font](../../../aspose.font/font/)‑designers kan gruppera fler än fyra teckensnitt i en enda familj. Föredragna familj‑ och underfamilj‑ID:n gör det möjligt för [Font](../../../aspose.font/font/)‑designers att inkludera de föredragna familj/underfamilj‑grupperingarna. Dessa ID:n finns endast om de skiljer sig från ID:n 1 och 2. |
| PreferredSubfamily | 17 | 17 Föredragen underfamilj (endast Windows); I Windows visas familjenamnet i [Font](../../../aspose.font/font/)‑menyn; underfamiljenamnet visas som stilnamn. Av historiska skäl har [Font](../../../aspose.font/font/)‑familjer innehållit högst fyra stilar, men [Font](../../../aspose.font/font/)‑designers kan gruppera fler än fyra teckensnitt i en enda familj. Föredragna familj‑ och underfamilj‑ID:n gör det möjligt för [Font](../../../aspose.font/font/)‑designers att inkludera de föredragna familj/underfamilj‑grupperingarna. Dessa ID:n finns endast om de skiljer sig från ID:n 1 och 2. |
| CompatibleFull | 18 | 18 Compatible Full (endast Macintosh); På Macintosh konstrueras menynamnet med hjälp av [Font](../../../aspose.font/font/)‑resursen. Detta matchar vanligtvis det fullständiga namnet. Om du vill att namnet på [Font](../../../aspose.font/font/) ska visas annorlunda än det fullständiga namnet kan du infoga det kompatibla fullständiga namnet i ID 18. Detta namn används inte av själva Mac OS, men kan användas av programutvecklare (t.ex. Adobe). |
| SampleText | 19 | 19 Exempeltext. Detta kan vara [Font](../../../aspose.font/font/)-namnet, eller någon annan text som designern anser vara den bästa exempeltexten för att visa hur [Font](../../../aspose.font/font/) ser ut. |
| PostScriptCID | 20 | Dess närvaro i ett teckensnitt betyder att nameID 6 innehåller ett PostScript‑teckensnittsnamn som är avsett att användas med “composefont”-anropet för att aktivera teckensnittet i en PostScript‑tolk. |
| WwsFamilyName | 21 | Används för att tillhandahålla ett WWS‑konformt familjenamn om posterna för ID 16 och 17 inte följer WWS‑modellen. |
| WwsSubfamilyName | 22 | Används tillsammans med ID 21; detta ID tillhandahåller ett WWS‑konformt underfamiljenamn (som bara återspeglar vikt, bredd och lutning) om posterna för ID 16 och 17 inte följer WWS‑modellen. |
| LightBackground | 23 | Detta ID, om det används i CPAL‑tabellens Palette Labels Array, anger att den motsvarande färgpaletten i CPAL‑tabellen är lämplig att använda med teckensnittet när det visas på en ljus bakgrund, såsom vit. |
| DarkBackground | 24 | Detta ID, om det används i CPAL‑tabellens Palette Labels Array, anger att den motsvarande färgpaletten i CPAL‑tabellen är lämplig att använda med teckensnittet när det visas på en mörk bakgrund, såsom svart. |
| VariationsPostScriptNamePrefix | 25 | Om det finns i ett variabelt teckensnitt kan det användas som familjeprefix i algoritmen för PostScript‑namngenerering för variations‑teckensnitt. |

## Se även

* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
