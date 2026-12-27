---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 método"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font para C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 método. Encuentra el índice del primer byte UTF-8 que necesita ser escapado en C++."
type: docs
weight: 500
url: /es/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Encuentra el índice del primer byte UTF-8 que necesita ser escapado.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | El texto UTF-8 a escanear. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## Ver también

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
