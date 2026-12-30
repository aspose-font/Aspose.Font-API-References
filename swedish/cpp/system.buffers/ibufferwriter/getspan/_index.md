---
title: "System::Buffers::IBufferWriter::GetSpan metod"
linktitle: "GetSpan"
second_title: "Aspose.Font för C++"
description: "System::Buffers::IBufferWriter::GetSpan metod. Returnerar ett Span som kan skrivas till, och som garanteras ha minst sizeHint element i C++."
type: docs
weight: 300
url: /sv/cpp/system.buffers/ibufferwriter/getspan/
---
## IBufferWriter::GetSpan method


Returnerar ett [Span](../../../system/span/) som kan skrivas till, och som garanteras ha minst **sizeHint** element.

```cpp
virtual System::Span<T> System::Buffers::IBufferWriter<T>::GetSpan(int32_t sizeHint=0)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sizeHint | int32_t | Det minsta antalet element som måste vara tillgängliga. |

### ReturnValue

Ett [Span](../../../system/span/) som kan skrivas till.

## Se även

* Class [Span](../../../system/span/)
* Class [IBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
