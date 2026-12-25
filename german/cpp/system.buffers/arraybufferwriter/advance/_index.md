---
title: "System::Buffers::ArrayBufferWriter::Advance-Methode"
linktitle: "Advance"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayBufferWriter::Advance-Methode. Benachrichtigt den Writer, dass eine bestimmte Menge an Daten in das Ausgabe‑Span/Memory in C++ geschrieben wurde."
type: docs
weight: 200
url: /de/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Benachrichtigt den Writer, dass **count** Datenmenge in den Ausgabespan/Memory geschrieben wurde.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Anzahl | int32_t | Die Anzahl der geschriebenen Elemente. |
## Hinweise



Sie müssen nach dem Aufruf von Advance einen neuen Puffer anfordern, um weitere Daten zu schreiben, und dürfen nicht in einen bereits erhaltenen Puffer schreiben.

## Siehe auch

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
