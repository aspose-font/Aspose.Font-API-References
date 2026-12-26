---
title: "System::Text::EncoderFallbackBuffer::Fallback метод"
linktitle: "Откат"
second_title: "Aspose.Font для C++"
description: "System::Text::EncoderFallbackBuffer::Fallback метод. Реализует фактическую процедуру отката в C++."
type: docs
weight: 100
url: /ru/cpp/system.text/encoderfallbackbuffer/fallback/
---
## EncoderFallbackBuffer::Fallback(char_t, int) method


Реализует фактическую процедуру отката.

```cpp
virtual bool System::Text::EncoderFallbackBuffer::Fallback(char_t charUnknown, int index)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| charUnknown | char_t | Кодировщик символов не может выполнить кодирование. |
| index | int | [Индекс](../../../system/index/) символа, вызвавшего ошибку. |

### ReturnValue

True, если буфер обрабатывает неизвестные символы, false, если игнорирует их.

## См. также

* Class [EncoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncoderFallbackBuffer::Fallback(char_t, char_t, int) method


Реализует фактическую процедуру отката.

```cpp
virtual bool System::Text::EncoderFallbackBuffer::Fallback(char_t charUnknownHigh, char_t charUnknownLow, int index)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| charUnknownHigh | char_t | Высокая часть суррогатной пары, вызвавшей ошибку. |
| charUnknownLow | char_t | Низкая часть суррогатной пары, вызвавшей ошибку. |
| index | int | [Индекс](../../../system/index/) символа, вызвавшего ошибку. |

### ReturnValue

True, если буфер обрабатывает неизвестные символы, false, если игнорирует их.

## См. также

* Class [EncoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
