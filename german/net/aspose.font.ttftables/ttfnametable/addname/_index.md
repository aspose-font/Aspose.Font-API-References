---
title: "TtfNameTable.AddName"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfNameTable-Methode. Fügt einen Eintrag in die Tabelle ein. Die hinzuzufügende Zeichenkettendatenkategorie wird durch den Parameter name angegeben"
type: docs
weight: 20
url: /de/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Fügt einen Eintrag in die Tabelle ein. Die Kategorie der Zeichenkettendaten, die hinzugefügt werden soll, wird durch den *name*-Parameter angegeben.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| nameId | NameId | Namensidentifikator, logische Zeichenkettenkategorie, angegeben durch die [`NameId`](../../ttfnametable.nameid/)‑Aufzählung |
| platformId | PlatformId | Plattformidentifikator |
| platformSpecificId | Int32 | Plattformspezifischer Codierungsidentifikator. Bitte verwenden Sie einen Wert aus einer der folgenden Aufzählungen – [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). Welche Aufzählung zu verwenden ist, wird durch den Kontext (*platformId*‑Parameter) bestimmt. |
| languageId | Int32 | Sprachidentifikator. Bitte verwenden Sie einen Wert aus den Aufzählungen [`MSLanguageId`](../../ttfnametable.mslanguageid/) oder [`MacLanguageId`](../../ttfnametable.maclanguageid/), abhängig vom Kontext, definiert durch den *platformId*-Parameter. |
| name | String | Tatsächliche Zeichenkettendaten |

### Siehe auch

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


