---
title: "System::ReadOnlyMemory class"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font für C++"
description: "System::ReadOnlyMemory class. Stellt ein schreibgeschütztes Speichersegment dar, das von einem Array in C++ unterstützt wird."
type: docs
weight: 6000
url: /de/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Stellt ein schreibgeschütztes Speichersegment dar, das von einem Array unterstützt wird.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [get_Empty](./get_empty/)() | Erhält eine leere [ReadOnlyMemory](./)-Instanz. |
| [get_Span](./get_span/)() const | Erhält einen schreibgeschützten Span, der den aktuellen Speicher darstellt. |
| [Slice](./slice/)(int32_t, int32_t) const | Erstellt einen Slice des aktuellen schreibgeschützten Speichers. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Erstellt eine [ReadOnlyMemory](./)-Instanz aus dem angegebenen Array. |
| [ToString](./tostring/)() const | Konvertiert den zeichenbasierten schreibgeschützten Speicher in eine Zeichenkettenrepräsentation. |
| [ToString](./tostring/)() const | Konvertiert den normalen schreibgeschützten Speicher in eine Zeichenkettenrepräsentation. |
## Hinweise


Stellt einen schreibgeschützten Span über den Array-Bereich bereit und unterstützt Slicing.
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
