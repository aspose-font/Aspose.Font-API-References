---
title: "طريقة System::Text::Encoder::GetByteCount"
linktitle: "GetByteCount"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::Encoder::GetByteCount. يحصل على عدد البايتات المطلوبة لتشفير الذاكرة المؤقتة في C++."
type: docs
weight: 400
url: /ar/cpp/system.text/encoder/getbytecount/
---
## Encoder::GetByteCount(ArrayPtr\<char_t\>, int, int, bool) method


يحصل على عدد البايتات المطلوبة لتشفير مخزن.

```cpp
virtual int System::Text::Encoder::GetByteCount(ArrayPtr<char_t> chars, int index, int count, bool flush)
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
* Class [Encoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## Encoder::GetByteCount(const char_t *, int, bool) method


يحصل على عدد البايتات المطلوبة لتشفير مخزن.

```cpp
virtual int System::Text::Encoder::GetByteCount(const char_t *chars, int count, bool flush)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| chars | const char_t * | الأحرف لتشفيرها. |
| عدد | int | عدد الأحرف المطلوب ترميزها. |
| flush | bool | إذا كان صحيحًا، ينظف حالة المشفر الداخلية بعد الحساب. |

### ReturnValue

عدد البايتات المطلوبة لتشفير الذاكرة المؤقتة.

## انظر أيضًا

* Class [Encoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
