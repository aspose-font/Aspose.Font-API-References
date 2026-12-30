---
title: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode método"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font para C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode método. Encuentra el índice del primer carácter UTF-16 que necesita ser escapado en C++."
type: docs
weight: 400
url: /es/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


Encuentra el índice del primer carácter UTF-16 que necesita ser escapado.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | const char16_t * | El texto UTF-16 a escanear. |
| textLength | int32_t | El número de caracteres en **text**. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## Ver también

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
