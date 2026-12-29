---
title: "System::Buffers::Text::Base64 class"
linktitle: "Base64"
second_title: "Aspose.Font для C++"
description: "System::Buffers::Text::Base64 class. Предоставляет методы для преобразования между бинарными данными и UTF-8‑закодированным текстом в формате base-64 в C++."
type: docs
weight: 100
url: /ru/cpp/system.buffers.text/base64/
---
## Base64 class


Предоставляет методы для преобразования между бинарными данными и текстом в кодировке UTF-8 в формате base-64.

```cpp
class Base64
```

## Методы

| Метод | Описание |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Декодирует UTF-8‑закодированный текст base-64 в диапазон байтов. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | Декодирует UTF-8‑закодированный текст base-64 на месте. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Кодирует диапазон байтов в UTF-8‑закодированный текст base-64. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Возвращает максимальное количество байтов, получаемое при декодировании указанного количества UTF-8‑байтов base-64. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Возвращает максимальное количество UTF-8‑байтов, получаемое при кодировании указанного количества байтов. |
## См. также

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
