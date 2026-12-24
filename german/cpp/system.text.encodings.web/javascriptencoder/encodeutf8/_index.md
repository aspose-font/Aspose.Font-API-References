---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 Methode"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font für C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 Methode. Escapet einen UTF-8-Eingabespann in einen UTF-8-Ausgabespann in C++."
type: docs
weight: 300
url: /de/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Wandelt einen UTF-8-Eingabebereich in einen UTF-8-Zielbereich um.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Der Quell-UTF-8-Text. |
| destination | Span\<uint8_t\> | Der Zielpuffer für die escapte Ausgabe. |
| bytesConsumed | int32_t\& | Die Anzahl der verbrauchten Quellbytes. |
| bytesWritten | int32_t\& | Die Anzahl der geschriebenen Zielbytes. |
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
