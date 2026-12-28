---
title: "TtfNameTable.UpdateName"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfNameTable-Methode. Aktualisiert den Namen in Datensätzen, die mit der angegebenen Plattformkombination aus platformId und platformSpecificId, dem Namen nameId und der Sprache languageId verknüpft sind."
type: docs
weight: 90
url: /de/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Aktualisiert den Namen in Datensatz(en), die sich auf die angegebene Plattform (Kombination aus platformId und platformSpecificId), Kategorie (nameId) und Sprache (languageId) beziehen.

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| platformId | PlatformId | Plattformidentifikator |
| platformSpecificId | UInt16 | Plattform‑spezifischer Kodierungsbezeichner |
| nameId | NameId | Namensidentifikator, logische Zeichenkettenkategorie, angegeben durch die [`NameId`](../../ttfnametable.nameid/)‑Aufzählung |
| languageId | UInt16 | Sprachbezeichner |
| newName | String | Neuer Name oder neue Zeichenkettendaten |

### Siehe auch

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


