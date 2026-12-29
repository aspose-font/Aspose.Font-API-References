---
title: "System::Buffers::SearchValues klass"
linktitle: "SearchValues"
second_title: "Aspose.Font för C++"
description: "System::Buffers::SearchValues klass. Tillhandahåller en oföränderlig, skrivskyddad uppsättning värden optimerad för effektiv sökning. Värden lagras i en hash-uppsättning, så Contains() utför en genomsnittlig O(1)-uppslagning i C++."
type: docs
weight: 900
url: /sv/cpp/system.buffers/searchvalues/
---
## SearchValues class


Tillhandahåller en oföränderlig, skrivskyddad uppsättning värden optimerad för effektiv sökning. Värden lagras i en hash-uppsättning, så [Contains()](./contains/) utför en genomsnittlig O(1)-uppslagning.

```cpp
template<typename T>class SearchValues : public System::Object
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av värdena att söka efter. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Contains](./contains/)(T) const | Bestämmer om det angivna värdet finns i uppsättningen. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Skapar en [SearchValues](./)-instans från den angivna uppsättningen av värden. |
| [SearchValues](./searchvalues/)() | Konstruerar en tom [SearchValues](./)-instans. |

## Se även

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
