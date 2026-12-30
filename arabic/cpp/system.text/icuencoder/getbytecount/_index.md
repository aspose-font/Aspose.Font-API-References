---
title: "System::Text::ICUEncoder::GetByteCount طريقة"
linktitle: "GetByteCount"
second_title: "Aspose.Font لـ C++"
description: "System::Text::ICUEncoder::GetByteCount طريقة. يحصل على عدد البايتات المطلوبة لترميز مخزن مؤقت في C++."
type: docs
weight: 400
url: /ar/cpp/system.text/icuencoder/getbytecount/
---
## ICUEncoder::GetByteCount(ArrayPtr\<char_t\>, int, int, bool) method


يحصل على عدد البايتات المطلوبة لتشفير مخزن.

```cpp
virtual int System::Text::ICUEncoder::GetByteCount(ArrayPtr<char_t> chars, int index, int count, bool flush)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| chars | ArrayPtr\<char_t\> | الأحرف لتشفيرها. |
| index | int | [Buffer](../../../system/buffer/) الإزاحة. |
| عدد | int | عدد الأحرف المطلوب ترميزها. |
| flush | bool | إذا كان صحيحًا، ينظف حالة المشفر الداخلية بعد الحساب. |

### ReturnValue

عدد البايتات المطلوبة لتشفير الذاكرة المؤقتة.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ICUEncoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## ICUEncoder::GetByteCount(const char_t *, int, bool) method


يحصل على عدد البايتات المطلوبة لتشفير مخزن.

```cpp
virtual int System::Text::ICUEncoder::GetByteCount(const char_t *chars, int count, bool flush)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| chars | const char_t * | الأحرف لتشفيرها. |
| عدد | int | عدد الأحرف المطلوب ترميزها. |
| flush | bool | إذا كان صحيحًا، ينظف حالة المشفر الداخلية بعد الحساب. |

### ReturnValue

عدد البايتات المطلوبة لتشفير الذاكرة المؤقتة.

## انظر أيضًا

* Class [ICUEncoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
