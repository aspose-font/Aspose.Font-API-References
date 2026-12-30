---
title: "System::Buffers::ArrayBufferWriter::Clear-Methode"
linktitle: "Löschen"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayBufferWriter::Clear-Methode. Löscht die in den zugrunde liegenden Puffer geschriebenen Daten in C++."
type: docs
weight: 300
url: /de/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


Löscht die in den zugrunde liegenden Puffer geschriebenen Daten.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## Hinweise



Sie müssen den [ArrayBufferWriter](../) zurücksetzen oder leeren, bevor Sie versuchen, ihn erneut zu verwenden.

Die ResetWrittenCount-Methode ist schneller, da sie nur den Index des Writers auf Null setzt, während die Clear-Methode zusätzlich den Inhalt des zugrunde liegenden Puffers auf Null setzt.

## Siehe auch

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
