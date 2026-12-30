---
title: "System::Buffers::ArrayBufferWriter::GetSpan‑Methode"
linktitle: "GetSpan"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan‑Methode. Gibt ein Span zurück, in das geschrieben werden kann und das mindestens die angeforderte Länge (angegeben durch sizeHint) hat. Wenn kein sizeHint angegeben ist (oder es gleich 0 ist), wird ein nicht‑leerer Puffer in C++ zurückgegeben."
type: docs
weight: 1000
url: /de/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


Gibt ein [Span](../../../system/span/) zurück, in das geschrieben werden kann und das mindestens die angeforderte Länge (angegeben durch **sizeHint**) hat. Wenn kein **sizeHint** angegeben ist (oder es gleich 0 ist), wird ein nicht‑leerer Puffer zurückgegeben.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sizeHint | int32_t | Die minimale Anzahl von Elementen, die verfügbar sein muss. |

### ReturnValue

Ein [Span](../../../system/span/), in den geschrieben werden kann.
## Hinweise



Dies wird niemals einen leeren [Span](../../../system/span/) zurückgeben.

Es gibt keine Garantie, dass aufeinanderfolgende Aufrufe denselben Puffer oder einen Puffer gleicher Größe zurückgeben.

Sie müssen nach dem Aufruf von Advance einen neuen Puffer anfordern, um weitere Daten zu schreiben, und dürfen nicht in einen bereits erhaltenen Puffer schreiben.

## Siehe auch

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
