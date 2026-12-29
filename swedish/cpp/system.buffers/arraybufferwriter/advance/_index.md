---
title: "System::Buffers::ArrayBufferWriter::Advance metod"
linktitle: "Advance"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayBufferWriter::Advance metod. Meddelar skrivaren att ett antal data har skrivits till utdata-Span/Memory i C++."
type: docs
weight: 200
url: /sv/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Meddelar skrivaren att **count** mängd data har skrivits till utdata-Span/Memory.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| count | int32_t | Antalet element som skrevs. |
## Anmärkningar



Du måste begära en ny buffer efter att ha anropat Advance för att fortsätta skriva mer data och kan inte skriva till en tidigare erhållen buffer.

## Se även

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
