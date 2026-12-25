---
title: "System::Memory Klasse"
linktitle: "Memory"
second_title: "Aspose.Font für C++"
description: "System::Memory-Klasse. Stellt ein veränderbares Speichersegment dar, das von einem Array in C++ unterstützt wird."
type: docs
weight: 5000
url: /de/cpp/system/memory/
---
## Memory class


Stellt ein veränderbares Speichersegment dar, das von einem Array unterstützt wird.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Kopiert den Inhalt dieses Speichers in den Zielspeicher. |
| static [get_Empty](./get_empty/)() | Liefert eine leere [Memory](./)-Instanz. |
| [get_Span](./get_span/)() const | Liefert einen Span, der den aktuellen Speicher darstellt. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | Konvertiert implizit [Memory](./) zu [ReadOnlyMemory](../readonlymemory/). |
| [Slice](./slice/)(int32_t, int32_t) const | Erstellt einen Slice des aktuellen Speichers. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Erstellt eine [Memory](./)-Instanz aus dem angegebenen Array. |
| [ToString](./tostring/)() const | Konvertiert den Zeichenspeicher in eine String-Darstellung. |
| [ToString](./tostring/)() const | Konvertiert den normalen Speicher in eine String-Darstellung. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Versucht, den Inhalt dieses Speichers in den Zielspeicher zu kopieren. |
## Hinweise


Stellt einen Span über den Array-Bereich bereit und unterstützt Slicing und Kopieren.
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
