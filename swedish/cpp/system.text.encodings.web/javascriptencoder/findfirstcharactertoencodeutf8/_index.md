---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 metod"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font för C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 metod. Hittar indexet för den första UTF-8-byte som måste escapetas i C++."
type: docs
weight: 500
url: /sv/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Hittar indexet för den första UTF-8-byte som måste escapas.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | UTF-8-texten att skanna. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## Se även

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
