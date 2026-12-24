---
title: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy Enum"
linktitle: "CffUpdateStringIndexStrategy"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy Enum. Gibt an, wie Strings zum CFF String INDEX Speicher hinzugefügt werden. Wenn wir versuchen, einen String zum CFF String INDEX hinzuzufügen, kann es vorkommen, dass dieser String bereits im String INDEX vorhanden ist. Mit der Option SearchForDuplicates können wir eine Suche im String INDEX erzwingen, um zu erkennen, ob dieser String bereits vorhanden ist oder nicht. Dieser Ansatz spart Platz in der String INDEX Struktur, erfordert jedoch mehr Zeit, um den String in C++ hinzuzufügen."
type: docs
weight: 1000
url: /de/cpp/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enum


Gibt an, wie Zeichenketten zum CFF String INDEX-Speicher hinzugefügt werden. Wenn wir versuchen, eine Zeichenkette in den CFF String INDEX einzufügen, kann es vorkommen, dass diese Zeichenkette bereits im String INDEX vorhanden ist. Mit der Option [SearchForDuplicates](../) können wir eine Suche im String INDEX erzwingen, um zu erkennen, ob diese Zeichenkette bereits vorhanden ist oder nicht. Dieser Ansatz spart Platz in der String INDEX-Struktur, erfordert jedoch mehr Zeit zum Hinzufügen der Zeichenkette.

```cpp
enum class CffUpdateStringIndexStrategy
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| SearchForDuplicates | 0 | Gibt an, dass die Suche nach dem hinzuzufügenden String in der String INDEX Struktur durchgeführt werden soll, um Duplikate zu vermeiden. |
| AddStringAsIs | 1 | Gibt an, dass beim Hinzufügen eines Strings keine Duplikatprüfungen durchgeführt werden sollen. Dieser Ansatz ist schneller, kann jedoch zu ineffizienter Speichernutzung für String INDEX führen. |

## Siehe auch

* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
