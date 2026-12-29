---
title: "System::Buffers::MemoryManager class"
linktitle: "MemoryManager"
second_title: "Aspose.Font für C++"
description: "System::Buffers::MemoryManager Klasse. Bietet eine Abstraktion zur Verwaltung von Speicherblöcken in C++."
type: docs
weight: 600
url: /de/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Stellt eine Abstraktion zur Verwaltung von Speicherblöcken bereit.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Elemente im Speicher. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Dispose](./dispose/)() override | Entsorgt den Speicher-Manager und gibt alle von ihm gehaltenen Ressourcen frei. |
| virtual [get_Memory](./get_memory/)() | Gibt ein [Memory<T>](../../system/memory/) zurück. |
| virtual [GetSpan](./getspan/)() | Gibt einen Span zurück, der den zugrunde liegenden Speicher umschließt. |
| virtual [Pin](./pin/)(int32_t) | Gibt einen Handle zum Speicher zurück, der festgepinnt wurde, sodass seine Adresse genommen werden kann. |
| virtual [Unpin](./unpin/)() | Zeigt an, dass der Speicher wieder verschoben werden kann; löst das vorherige Pinnen des Speichers. |

## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
