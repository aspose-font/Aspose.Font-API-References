---
title: "Метод System::Text::Unicode::Utf8::FromUtf16"
linktitle: "FromUtf16"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Unicode::Utf8::FromUtf16. Преобразует span UTF-16 символов в span UTF-8 байтов в C++."
type: docs
weight: 100
url: /ru/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


Преобразует диапазон символов UTF-16 в диапазон байтов UTF-8.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| source | ReadOnlySpan\<char16_t\> | Исходные символы UTF-16. |
| destination | Span\<uint8_t\> | Буфер назначения для UTF-8 байтов. |
| charsRead | int32_t\& | Количество исходных символов, потреблённых. |
| bytesWritten | int32_t\& | Количество записанных байтов назначения. |
| replaceInvalidSequences | bool | Нужно ли заменять недопустимые последовательности символом замены. |
| isFinalBlock | bool | Является ли это последним блоком ввода. |

### ReturnValue

Состояние операции.

## См. также

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
