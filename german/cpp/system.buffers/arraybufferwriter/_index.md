---
title: "System::Buffers::ArrayBufferWriter Klasse"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayBufferWriter Klasse. Stellt einen heap-basierten, array-gestützten Ausgabespeicher dar, in den Daten in C++ geschrieben werden können."
type: docs
weight: 100
url: /de/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Stellt ein heap‑basiertes, array‑basiertes Ausgabesink dar, in das Daten geschrieben werden können.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der vom Writer gehaltenen Elemente. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Benachrichtigt den Writer, dass **count** Datenmenge in den Ausgabespan/Memory geschrieben wurde. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Erstellt eine Instanz eines [ArrayBufferWriter](./), in die Daten geschrieben werden können, mit der standardmäßigen Anfangskapazität. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Erstellt eine Instanz eines [ArrayBufferWriter](./), in die Daten geschrieben werden können, mit einer angegebenen Anfangskapazität. |
| [Clear](./clear/)() | Löscht die in den zugrunde liegenden Puffer geschriebenen Daten. |
| [get_Capacity](./get_capacity/)() const | Gibt die gesamte im zugrunde liegenden Puffer verfügbare Menge zurück. |
| [get_FreeCapacity](./get_freecapacity/)() const | Gibt die verfügbare Menge an Speicher zurück, in die noch geschrieben werden kann, ohne dass der zugrunde liegende Puffer wachsen muss. |
| [get_WrittenCount](./get_writtencount/)() const | Gibt die bisher in den zugrunde liegenden Puffer geschriebenen Datenmenge zurück. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Gibt die bisher in den zugrunde liegenden Puffer geschriebenen Daten als [ReadOnlyMemory](../../system/readonlymemory/) zurück. |
| [get_WrittenSpan](./get_writtenspan/)() const | Gibt die bisher in den zugrunde liegenden Puffer geschriebenen Daten als [ReadOnlySpan](../../system/readonlyspan/) zurück. |
| [GetMemory](./getmemory/)(int32_t) override | Gibt ein [Memory](../../system/memory/) zum Schreiben zurück, das mindestens die angeforderte Länge (angegeben durch **sizeHint**) hat. Wenn kein **sizeHint** angegeben ist (oder es gleich 0 ist), wird ein nicht-leerer Puffer zurückgegeben. |
| [GetSpan](./getspan/)(int32_t) override | Gibt ein [Span](../../system/span/) zum Schreiben zurück, das mindestens die angeforderte Länge (angegeben durch **sizeHint**) hat. Wenn kein **sizeHint** angegeben ist (oder es gleich 0 ist), wird ein nicht-leerer Puffer zurückgegeben. |
| [ResetWrittenCount](./resetwrittencount/)() | Setzt die in den zugrunde liegenden Puffer geschriebenen Daten zurück, ohne dessen Inhalt zu nullen. |

## Siehe auch

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
