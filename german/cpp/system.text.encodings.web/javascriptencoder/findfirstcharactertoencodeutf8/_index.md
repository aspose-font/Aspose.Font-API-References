---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 Methode"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font für C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 Methode. Findet den Index des ersten UTF-8-Bytes, das in C++ escapet werden muss."
type: docs
weight: 500
url: /de/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Findet den Index des ersten UTF-8-Bytes, das escaped werden muss.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Der zu scannende UTF-8-Text. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## Siehe auch

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
