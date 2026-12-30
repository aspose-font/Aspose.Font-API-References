---
title: "System::Buffers::ArrayBufferWriter::GetMemory‑Methode"
linktitle: "GetMemory"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory‑Methode. Gibt ein Memory zurück, in das geschrieben werden kann und das mindestens die angeforderte Länge (angegeben durch sizeHint) hat. Wenn kein sizeHint angegeben ist (oder es gleich 0 ist), wird ein nicht‑leerer Puffer in C++ zurückgegeben."
type: docs
weight: 900
url: /de/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


Gibt ein [Memory](../../../system/memory/) zurück, in das geschrieben werden kann und das mindestens die angeforderte Länge (angegeben durch **sizeHint**) hat. Wenn kein **sizeHint** angegeben ist (oder es gleich 0 ist), wird ein nicht‑leerer Puffer zurückgegeben.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sizeHint | int32_t | Die minimale Anzahl von Elementen, die verfügbar sein muss. |

### ReturnValue

Ein [Memory](../../../system/memory/), in das geschrieben werden kann.
## Hinweise



Dies wird niemals ein leeres [Memory](../../../system/memory/) zurückgeben.

Es gibt keine Garantie, dass aufeinanderfolgende Aufrufe denselben Puffer oder einen Puffer gleicher Größe zurückgeben.

Sie müssen nach dem Aufruf von Advance einen neuen Puffer anfordern, um weitere Daten zu schreiben, und dürfen nicht in einen bereits erhaltenen Puffer schreiben.

## Siehe auch

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
