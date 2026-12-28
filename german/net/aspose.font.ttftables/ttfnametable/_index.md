---
title: "Klasse TtfNameTable"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfNameTable‑Klasse. Stellt die Namens‑tabelle der TTF‑Schriftdatei dar."
type: docs
weight: 1220
url: /de/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

Stellt die "name"-Tabelle der TTF-Schriftdatei dar.

```csharp
public class TtfNameTable : TtfTableBase
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ermittelt den Offset vom Anfang von sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Verweis auf das TTF-Tabellen-Repository. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Ermittelt den Tabellen-Tag. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Extrahiert alle mehrsprachigen Zeichenketten aus dem übergebenen *mlNames*-Objekt und erstellt für jede extrahierte Zeichenkette die entsprechende NameRecord‑Struktur unter Verwendung der übergebenen Parameter *platformId*, *platformSpecificId* und *nameId*. Der Wert für das Feld languageID wird aus dem *mlNames*-Objekt extrahiert. Der neu erstellte Datensatz wird zur Tabelle hinzugefügt. Wird ein Datensatz gefunden, der mit den Feldern platformID, platformSpecificID, nameID und langugeId übereinstimmt, wird der neu erstellte Datensatz nicht hinzugefügt und nur die Zeichenkettendaten des bestehenden Datensatzes aktualisiert. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Fügt einen Eintrag in die Tabelle ein. Die Kategorie der Zeichenkettendaten, die hinzugefügt werden soll, wird durch den *name*-Parameter angegeben. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Löscht alle Datensätze, die sich auf die angegebene Plattform beziehen. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Löscht alle Datensätze, die sich auf die übergebenen Parameter beziehen. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Löscht Datensatz(e), die zu den angegebenen Parametern gehören. |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Löscht alle Datensätze, die sich auf den übergebenen nameId‑Parameter beziehen. |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Gibt alle [`NameRecord`](../ttfnametable.namerecord/)‑Strukturen aus der Tabelle zurück |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | Gibt einen Namen anhand von nameId zurück. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Gibt einen Namen anhand von nameId zurück, wobei der übergebene Plattform‑Identifikator verwendet wird. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Gibt einen Namen als Objekt des Typs [`MultiLanguageString`](../../aspose.font/multilanguagestring/) zurück. Die Methode sammelt alle NameRecord‑Strukturen, die mit den übergebenen Parametern nameId, platformId und platformSpecificId übereinstimmen, und erstellt anschließend ein Ergebnisobjekt basierend auf dieser Struktur‑Liste. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Gibt einen Namen anhand von nameId zurück, falls gefunden, sonst null. |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | Gibt alle [`NameRecord`](../ttfnametable.namerecord/)‑Strukturen zurück, deren NameId‑Feld dem übergebenen *nameId*-Wert entspricht. Wenn keine Datensätze gefunden werden, wird ein leeres Array zurückgegeben. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Aktualisiert den Namen in Datensatz(en), die sich auf die angegebene Plattform (Kombination aus platformId und platformSpecificId), Kategorie (nameId) und Sprache (languageId) beziehen. |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Wählt alle Datensätze aus, die zur logischen Zeichenkettenkategorie gehören, angegeben durch den Parameter nameId, und aktualisiert das Namensfeld (Zeichenkettendaten) in diesen Datensätzen. Felder, die sich auf die Plattform (platformID, plattformspezifische Codierungs-ID) und die Sprache (Language ID) beziehen, werden von dieser Methode nicht beeinflusst. Nur die Zeichenkettendaten des Namens werden durch einen neuen Namen ersetzt. Verwenden Sie diese Methode mit Vorsicht, da sie die ursprünglichen Namen für alle Plattformen und Sprachen, die zu nameId gehören, ersetzt. Es kann zu Konflikten führen, wenn die ursprünglichen Namen unterschiedliche Werte hatten, da der Ersetzungsvorgang alle diese Werte durch einen einzigen neuen Wert ändert. Und dieser neue Wert kann eine logische Inkonsistenz mit einigen Plattformen und Sprachen aufweisen. Diese Methode ist nützlich für Fälle, in denen der ursprüngliche Name eine einheitliche Darstellung für alle Plattformen und Sprachen hat, zum Beispiel wenn die Zeichenkettendaten des Namens in englischer Sprache vorliegen. |

## Weitere Mitglieder

| Name | Beschreibung |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Macintosh-Plattform-Sprach-ID-Aufzählung. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Stellt die Macintosh-Plattform PlatformSpecificId-Aufzählung dar. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Microsoft-Plattform-Sprach‑ID‑Aufzählung. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Stellt die Microsoft-Plattform PlatformSpecificId‑Aufzählung dar. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | Stellt NameId dar. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | Stellt die NameRecord-Struktur der 'name'-Tabelle dar |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | Stellt die PlatformId‑Aufzählung dar. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Stellt die plattformspezifische Unicode‑Aufzählung dar. |

### Siehe auch

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


