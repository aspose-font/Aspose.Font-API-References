---
title: "Enum TtfNameTable.NameId"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfNameTableNameId Enum. Stellt NameId dar."
type: docs
weight: 1270
url: /de/net/aspose.font.ttftables/ttfnametable.nameid/
---
## TtfNameTable.NameId enumeration

Stellt NameId dar.

```csharp
public enum NameId : ushort
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| CopyrightNotice | `0` | 0 Urheberrechtshinweis. |
| FontFamily | `1` | 1 Font-Familie. Dieser String ist der Font-Familienname, den der Benutzer auf Macintosh-Plattformen sieht. |
| FontSubfamily | `2` | 2 Font-Subfamilie. Dieser String ist die Font-Subfamilie, die der Benutzer auf Macintosh-Plattformen sieht. |
| UniqueFontId | `3` | 3 Eindeutige Subfamilienidentifikation (Apple-Spezifikation). 3 Eindeutiger Font-Identifikator (MS-Spezifikation). |
| FullName | `4` | 4 Vollständiger Name des Fonts. |
| Version | `5` | 5 Version der Namens-Tabelle. |
| PostScriptName | `6` | 6 PostScript-Name des Fonts. Hinweis: Ein Font darf nur einen PostScript-Namen haben und dieser Name muss ASCII sein. |
| TrademarkNotice | `7` | 7 Markenhinweis. |
| ManufacturerName | `8` | 8 Herstellername. |
| DesignerName | `9` | 9 Designer; Name des Designers der Schriftart. |
| Description | `10` | 10 Beschreibung; Beschreibung der Schriftart. Kann Revisionsinformationen, Nutzungsempfehlungen, Geschichte, Merkmale usw. enthalten. |
| UrlVendor | `11` | 11 URL des Font-Anbieters (mit Protokoll, z. B. http://, ftp://). Wenn eine eindeutige Seriennummer in der URL eingebettet ist, kann sie zur Registrierung des Fonts verwendet werden. |
| UrlDesigner | `12` | 12 URL des Font-Designers (mit Protokoll, z. B. http://, ftp://). |
| LicenseDescription | `13` | 13 Lizenzbeschreibung; Beschreibung, wie der Font rechtlich verwendet werden darf, oder verschiedene Beispielszenarien für lizenzierte Nutzung. Dieses Feld sollte in klarer Sprache verfasst sein, nicht in Rechtssprache. |
| LicenseInfoUrl | `14` | 14 URL zu Lizenzinformationen, wo zusätzliche Lizenzdetails gefunden werden können. |
| PreferredFamily | `16` | 15 Reserviert 16 Bevorzugte Familie (nur Windows); In Windows wird der Familienname im Font-Menü angezeigt; der Subfamilienname wird als Stilname präsentiert. Aus historischen Gründen enthalten Font-Familien maximal vier Stile, aber Font-Designer können mehr als vier Fonts zu einer einzigen Familie gruppieren. Die IDs für Bevorzugte Familie und Bevorzugte Subfamilie ermöglichen es Font-Designern, die bevorzugten Familien-/Subfamilien‑Gruppierungen anzugeben. Diese IDs sind nur vorhanden, wenn sie von den IDs 1 und 2 abweichen. |
| PreferredSubfamily | `17` | 17 Bevorzugte Subfamilie (nur Windows); In Windows wird der Familienname im Font-Menü angezeigt; der Subfamilienname wird als Stilname präsentiert. Aus historischen Gründen enthalten Font-Familien maximal vier Stile, aber Font-Designer können mehr als vier Fonts zu einer einzigen Familie gruppieren. Die IDs für Bevorzugte Familie und Bevorzugte Subfamilie ermöglichen es Font-Designern, die bevorzugten Familien-/Subfamilien‑Gruppierungen anzugeben. Diese IDs sind nur vorhanden, wenn sie von den IDs 1 und 2 abweichen. |
| CompatibleFull | `18` | 18 Kompatibler Vollname (nur Macintosh); Auf dem Macintosh wird der Menüname mithilfe der Font-Ressource erstellt. Dieser entspricht normalerweise dem Vollnamen. Wenn Sie möchten, dass der Font-Name anders als der Vollname angezeigt wird, können Sie den kompatiblen Vollnamen in ID 18 einfügen. Dieser Name wird vom Mac‑OS selbst nicht verwendet, kann aber von Anwendungsentwicklern (z. B. Adobe) genutzt werden. |
| SampleText | `19` | 19 Beispieltext. Dies kann der Font-Name sein oder jeder andere Text, den der Designer für den besten Beispieltext hält, um zu zeigen, wie der Font aussieht. |
| PostScriptCID | `20` | Seine Präsenz in einem Font bedeutet, dass nameID 6 einen PostScript-Font-Namen enthält, der mit dem Aufruf „composefont“ verwendet werden soll, um den Font in einem PostScript‑Interpreter zu aktivieren. |
| WwsFamilyName | `21` | Wird verwendet, um einen WWS-konformen Familiennamen bereitzustellen, falls die Einträge für die IDs 16 und 17 nicht dem WWS‑Modell entsprechen. |
| WwsSubfamilyName | `22` | In Verbindung mit ID 21 verwendet, liefert diese ID einen WWS-konformen Subfamiliennamen (der nur Gewicht-, Breiten- und Neigungsattribute widerspiegelt), falls die Einträge für die IDs 16 und 17 nicht dem WWS-Modell entsprechen. |
| LightBackground | `23` | Diese ID gibt, wenn sie im Palette Labels Array der CPAL‑Tabelle verwendet wird, an, dass die entsprechende Farbpalette in der CPAL‑Tabelle für die Verwendung mit der Schrift geeignet ist, wenn sie auf einem hellen Hintergrund wie Weiß angezeigt wird. |
| DarkBackground | `24` | Diese ID gibt, wenn sie im Palette Labels Array der CPAL‑Tabelle verwendet wird, an, dass die entsprechende Farbpalette in der CPAL‑Tabelle für die Verwendung mit der Schrift geeignet ist, wenn sie auf einem dunklen Hintergrund wie Schwarz angezeigt wird. |
| VariationsPostScriptNamePrefix | `25` | Falls sie in einer variablen Schrift vorhanden ist, kann sie als Familienpräfix im Algorithmus zur PostScript‑Namensgenerierung für Variation Fonts verwendet werden. |

### Siehe auch

* class [TtfNameTable](../ttfnametable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


