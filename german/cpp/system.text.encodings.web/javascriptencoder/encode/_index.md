---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode Methode"
linktitle: "Encode"
second_title: "Aspose.Font für C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode Methode. Escapet einen UTF-16-Eingabespann in einen UTF-16-Ausgabespann in C++."
type: docs
weight: 200
url: /de/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Wandelt einen UTF-16-Eingabebereich in einen UTF-16-Zielbereich um.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | ReadOnlySpan\<char16_t\> | Der Quell-UTF-16-Text. |
| destination | Span\<char16_t\> | Der Zielpuffer für die escapte Ausgabe. |
| charsConsumed | int32_t\& | Die Anzahl der verbrauchten Quellzeichen. |
| charsWritten | int32_t\& | Die Anzahl der geschriebenen Zielzeichen. |
| isFinalBlock | bool | Ob dies der letzte Eingabeblock ist. |

### ReturnValue

Der Operationsstatus.

## Siehe auch

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
