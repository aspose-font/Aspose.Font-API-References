---
title: "System::Buffers::Text::Base64::EncodeToUtf8 metod"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font för C++"
description: "System::Buffers::Text::Base64::EncodeToUtf8 metod. Kodar intervallet av byte till UTF-8-kodad base-64-text i C++."
type: docs
weight: 300
url: /sv/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Kodar spannet av byte till UTF-8-kodad base-64-text.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| källa | ReadOnlySpan\<uint8_t\> | Intervallet av byte att koda. |
| destination | Span\<uint8_t\> | Målintervallet för den kodade texten. |
| förbrukade | int32_t\& | Antalet källbyte som förbrukats. |
| skrivna | int32_t\& | Antalet byte som skrivits till destinationen. |

### ReturnValue

Status för operationen.

## Se även

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
