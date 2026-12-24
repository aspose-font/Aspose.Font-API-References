---
title: "System::Text::Unicode::Utf8::FromUtf16 Methode"
linktitle: "FromUtf16"
second_title: "Aspose.Font für C++"
description: "System::Text::Unicode::Utf8::FromUtf16 Methode. Konvertiert ein Span von UTF-16‑Zeichen in ein Span von UTF-8‑Bytes in C++."
type: docs
weight: 100
url: /de/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


Konvertiert einen Bereich von UTF-16‑Zeichen in einen Bereich von UTF-8‑Bytes.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Quelle | ReadOnlySpan\<char16_t\> | Die UTF-16‑Quellzeichen. |
| destination | Span\<uint8_t\> | Der Zielpuffer für die UTF-8‑Bytes. |
| charsRead | int32_t\& | Die Anzahl der verbrauchten Quellzeichen. |
| bytesWritten | int32_t\& | Die Anzahl der geschriebenen Zielbytes. |
| replaceInvalidSequences | bool | Ob ungültige Sequenzen durch das Ersatzzeichen ersetzt werden sollen. |
| isFinalBlock | bool | Ob dies der letzte Eingabeblock ist. |

### ReturnValue

Der Operationsstatus.

## Siehe auch

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
