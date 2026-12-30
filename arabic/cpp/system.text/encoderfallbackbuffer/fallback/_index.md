---
title: "System::Text::EncoderFallbackBuffer::Fallback طريقة"
linktitle: "العودة"
second_title: "Aspose.Font لـ C++"
description: "System::Text::EncoderFallbackBuffer::Fallback طريقة. ينفّذ إجراء العودة الفعلي في C++."
type: docs
weight: 100
url: /ar/cpp/system.text/encoderfallbackbuffer/fallback/
---
## EncoderFallbackBuffer::Fallback(char_t, int) method


ينفّذ إجراء fallback الفعلي.

```cpp
virtual bool System::Text::EncoderFallbackBuffer::Fallback(char_t charUnknown, int index)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| charUnknown | char_t | فشل مشفر الأحرف في الترميز. |
| index | int | [Index](../../../system/index/) للرمز الذي تسبب في الخطأ. |

### ReturnValue

صحيح إذا كان المخزن المؤقت يعالج الأحرف غير المعروفة، خطأ إذا كان يتجاهلها.

## انظر أيضًا

* Class [EncoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncoderFallbackBuffer::Fallback(char_t, char_t, int) method


ينفّذ إجراء fallback الفعلي.

```cpp
virtual bool System::Text::EncoderFallbackBuffer::Fallback(char_t charUnknownHigh, char_t charUnknownLow, int index)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| charUnknownHigh | char_t | الجزء العالي من زوج الاستبدال الذي تسبب في الخطأ. |
| charUnknownLow | char_t | الجزء المنخفض من زوج الاستبدال الذي تسبب في الخطأ. |
| index | int | [Index](../../../system/index/) للرمز الذي تسبب في الخطأ. |

### ReturnValue

صحيح إذا كان المخزن المؤقت يعالج الأحرف غير المعروفة، خطأ إذا كان يتجاهلها.

## انظر أيضًا

* Class [EncoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
