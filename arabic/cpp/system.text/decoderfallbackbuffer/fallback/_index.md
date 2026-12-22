---
title: "System::Text::DecoderFallbackBuffer::Fallback طريقة"
linktitle: "العودة"
second_title: "Aspose.Font لـ C++"
description: "System::Text::DecoderFallbackBuffer::Fallback طريقة. ينفذ إجراء العودة الفعلي في C++."
type: docs
weight: 100
url: /ar/cpp/system.text/decoderfallbackbuffer/fallback/
---
## DecoderFallbackBuffer::Fallback method


ينفّذ إجراء fallback الفعلي.

```cpp
virtual bool System::Text::DecoderFallbackBuffer::Fallback(ArrayPtr<uint8_t> bytesUnknown, int index)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| bytesUnknown | ArrayPtr\<uint8_t\> | [Array](../../../system/array/) من البايتات بما فيها البايت الذي يفشل المُفكك في فك تشفيره. |
| index | int | [Index](../../../system/index/) للبايت الذي تسبب في الخطأ. |

### ReturnValue

صحيح إذا كان المخزن المؤقت يعالج البايتات غير المعروفة، خطأ إذا كان يتجاهلها.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DecoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
