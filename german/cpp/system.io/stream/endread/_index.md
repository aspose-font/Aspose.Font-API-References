---
title: "System::IO::Stream::EndRead method"
linktitle: "EndRead"
second_title: "Aspose.Font für C++"
description: "System::IO::Stream::EndRead-Methode. Wartet, bis die angegebene asynchrone Leseoperation in C++ abgeschlossen ist."
type: docs
weight: 600
url: /de/cpp/system.io/stream/endread/
---
## Stream::EndRead method


Wartet, bis die angegebene asynchrone Leseoperation abgeschlossen ist.

```cpp
virtual int System::IO::Stream::EndRead(System::SharedPtr<System::IAsyncResult> asyncResult)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| asyncResult | System::SharedPtr\<System::IAsyncResult\> | Ein [IAsyncResult](../../../system/iasyncresult/) Objekt, das einen asynchronen Lesevorgang darstellt |

### ReturnValue

Die Anzahl der während des Lesevorgangs gelesenen Bytes, dargestellt durch **asyncResult**

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [Stream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
