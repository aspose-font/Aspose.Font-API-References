---
title: "Aufzählung CffUpdateStringIndexStrategy"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.CffDataProviders.CffUpdateStringIndexStrategy Aufzählung. Gibt an, wie Zeichenketten im CFF String INDEX-Speicher hinzugefügt werden. Wenn wir versuchen, eine Zeichenkette in den CFF String INDEX einzufügen, kann es vorkommen, dass diese Zeichenkette bereits im String INDEX vorhanden ist. Mit der Option SearchForDuplicates können wir eine Suche im String INDEX erzwingen, um zu erkennen, ob die Zeichenkette bereits vorhanden ist oder nicht. Dieser Ansatz spart Platz in der String INDEX-Struktur, erfordert jedoch mehr Zeit zum Hinzufügen der Zeichenkette."
type: docs
weight: 70
url: /de/net/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enumeration

Gibt an, wie Zeichenketten zum CFF String INDEX‑Speicher hinzugefügt werden. Wenn wir versuchen, eine Zeichenkette in den CFF String INDEX einzufügen, kann es vorkommen, dass diese Zeichenkette bereits im String INDEX vorhanden ist. Mit der Option SearchForDuplicates können wir die Suche im String INDEX erzwingen, um zu erkennen, ob diese Zeichenkette bereits vorhanden ist oder nicht. Dieser Ansatz spart Platz in der String INDEX‑Struktur, erfordert jedoch mehr Zeit zum Hinzufügen der Zeichenkette.

```csharp
public enum CffUpdateStringIndexStrategy
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| SearchForDuplicates | `0` | Gibt an, dass die Suche nach der hinzuzufügenden Zeichenkette in der String INDEX-Struktur durchgeführt werden soll, um Duplikate zu vermeiden. |
| AddStringAsIs | `1` | Gibt an, dass beim Hinzufügen einer Zeichenkette keine Duplikatprüfungen durchgeführt werden sollen. Dieser Ansatz ist schneller, kann jedoch zu ineffizienter Speichernutzung für String INDEX führen. |

### Siehe auch

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


