---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfNameTable-Methode. Extrahiert alle mehrsprachigen Zeichenketten aus dem übergebenen mlNames-Objekt und erstellt für jede extrahierte Zeichenkette eine entsprechende NameRecord-Struktur unter Verwendung der übergebenen Parameter platformId, platformSpecificId und nameId. Der Wert für das Feld languageID wird aus dem mlNames-Objekt extrahiert. Der neu erstellte Datensatz wird in die Tabelle eingefügt. Wird ein Datensatz gefunden, der mit den gerade erstellten Feldern platformID, platformSpecificID, nameID und languageId übereinstimmt, wird der neue Datensatz nicht hinzugefügt und nur die Zeichenkettendaten des bestehenden Datensatzes werden aktualisiert."
type: docs
weight: 10
url: /de/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Extrahiert alle mehrsprachigen Zeichenketten aus dem übergebenen *mlNames*-Objekt und erstellt für jede extrahierte Zeichenkette die entsprechende NameRecord‑Struktur unter Verwendung der übergebenen Parameter *platformId*, *platformSpecificId* und *nameId*. Der Wert für das Feld languageID wird aus dem *mlNames*-Objekt extrahiert. Der neu erstellte Datensatz wird zur Tabelle hinzugefügt. Wird ein Datensatz gefunden, der mit den Feldern platformID, platformSpecificID, nameID und langugeId übereinstimmt, wird der neu erstellte Datensatz nicht hinzugefügt und nur die Zeichenkettendaten des bestehenden Datensatzes aktualisiert.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| mlNames | MultiLanguageString | Mehrsprachige Zeichenkette |
| platformId | PlatformId | Plattformidentifikator |
| platformSpecificId | UInt16 | Plattform‑spezifischer Kodierungsbezeichner |
| nameId | NameId | Namensidentifikator, logische Zeichenkettenkategorie, angegeben durch die [`NameId`](../../ttfnametable.nameid/)‑Aufzählung |

### Siehe auch

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


