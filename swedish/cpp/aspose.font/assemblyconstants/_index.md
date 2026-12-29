---
title: "Aspose::Font::AssemblyConstants klass"
linktitle: "AssemblyConstants"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::AssemblyConstants klass. Definierar de konstanter som deltar i licenskontrollen för komponenten. Dessa brukade definieras direkt som assembly-attribut, men jag flyttade dem till en separat klass eftersom jag i .NET Compact Framework inte kan komma åt assembly-attribut. Nu använder licenskoden, när den kompileras för .NET Compact Framework, dessa konstanter istället för assembly-attributen i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font/assemblyconstants/
---
## AssemblyConstants class


Definierar de konstanter som deltar i licenskontrollen för komponenten. Dessa definierades tidigare direkt som sammansättningsattribut, men jag flyttade dem till en separat klass eftersom jag i .NET Compact Framework inte kan komma åt sammansättningsattribut. Nu använder licenskoden när den kompileras för .NET Compact Framework dessa konstanter istället för sammansättningsattributen.

```cpp
class AssemblyConstants
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AssemblyConstants](./assemblyconstants/)() |  |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [Family](./family/) |  |
| static [Platform](./platform/) |  |
| static [Product](./product/) | Detta används av **Aspose** licenskod för att verifiera att licensen gäller rätt produkt. |
| static [ReleaseDate](./releasedate/) | Detta används av **Aspose** licenskod för att kontrollera prenumerationsutgång. Du måste sätta detta till datumet då du publicerar en release eller en hotfix. |
| static [Title](./title/) |  |
| static [Version](./version/) | Versionen av assemblyn. |
## Se även

* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
