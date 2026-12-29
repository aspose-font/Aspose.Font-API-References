---
title: "TtfNameTable.UpdateNamesByNameId"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfNameTable-Methode. Wählt alle Datensätze aus, die zur logischen Zeichenkettenkategorie gehören, die durch den Parameter nameId angegeben ist, und aktualisiert die Zeichenkettendaten des Namensfeldes in diesen Datensätzen. Felder, die sich auf die Plattform platformID, plattformspezifische Codierungs-ID und die Sprach-ID Language ID beziehen, werden von dieser Methode nicht beeinflusst. Nur die Namenszeichenkette wird durch einen neuen Namen ersetzt. Verwenden Sie diese Methode mit Vorsicht, da sie die ursprünglichen Namen für alle Plattformen und Sprachen, die zu nameId gehören, ersetzt. Sie kann zu Konflikten führen, wenn die ursprünglichen Namen unterschiedliche Werte hatten, da der Ersetzungsvorgang all diese Werte durch einen einzigen neuen Wert ändert. Und dieser neue Wert kann eine logische Inkonsistenz mit einigen Plattformen und Sprachen aufweisen. Diese Methode ist nützlich für Fälle, in denen der ursprüngliche Name eine einheitliche Darstellung für alle Plattformen und Sprachen hat, zum Beispiel wenn die Namenszeichenkette in englischer Sprache vorliegt."
type: docs
weight: 100
url: /de/net/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable.UpdateNamesByNameId method

Wählt alle Datensätze aus, die zur logischen Zeichenkettenkategorie gehören, angegeben durch den Parameter nameId, und aktualisiert das Namensfeld (Zeichenkettendaten) in diesen Datensätzen. Felder, die sich auf die Plattform (platformID, plattformspezifische Codierungs-ID) und die Sprache (Language ID) beziehen, werden von dieser Methode nicht beeinflusst. Nur die Zeichenkettendaten des Namens werden durch einen neuen Namen ersetzt. Verwenden Sie diese Methode mit Vorsicht, da sie die ursprünglichen Namen für alle Plattformen und Sprachen, die zu nameId gehören, ersetzt. Es kann zu Konflikten führen, wenn die ursprünglichen Namen unterschiedliche Werte hatten, da der Ersetzungsvorgang alle diese Werte durch einen einzigen neuen Wert ändert. Und dieser neue Wert kann eine logische Inkonsistenz mit einigen Plattformen und Sprachen aufweisen. Diese Methode ist nützlich für Fälle, in denen der ursprüngliche Name eine einheitliche Darstellung für alle Plattformen und Sprachen hat, zum Beispiel wenn die Zeichenkettendaten des Namens in englischer Sprache vorliegen.

```csharp
public void UpdateNamesByNameId(NameId nameId, string newName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| nameId | NameId | Namensidentifikator, logische Zeichenkettenkategorie, angegeben durch die [`NameId`](../../ttfnametable.nameid/)‑Aufzählung |
| newName | String | Neuer Name oder neue Zeichenkettendaten |

### Siehe auch

* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


