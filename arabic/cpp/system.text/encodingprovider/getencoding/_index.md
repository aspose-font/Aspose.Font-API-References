---
title: "طريقة System::Text::EncodingProvider::GetEncoding"
linktitle: "GetEncoding"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::EncodingProvider::GetEncoding. يحصل على الترميز المرتبط بالاسم المحدد في C++."
type: docs
weight: 100
url: /ar/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


يحصل على الترميز المرتبط بالاسم المحدد.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | const String\& | اسم الترميز المراد استرجاعه. |

### ReturnValue

مؤشر مشترك إلى كائن [Encoding](../../encoding/) المرتبط بالاسم المحدد، أو nullptr إذا لم يكن الترميز مدعومًا من قبل هذا الموفر.
## ملاحظات



من المفترض أن يتم تجاوز هذه الطريقة في فئة مشتقة.

## انظر أيضًا

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


يحصل على الترميز المرتبط بمعرف صفحة الشيفرة المحدد.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| صفحة الترميز | int | معرف صفحة الترميز للترميز المراد استرجاعه. |

### ReturnValue

مؤشر مشترك إلى كائن [Encoding](../../encoding/) المرتبط بصفحة الترميز المحددة، أو nullptr إذا لم يكن الترميز مدعومًا من قبل هذا الموفر.
## ملاحظات



من المفترض أن يتم تجاوز هذه الطريقة في فئة مشتقة.

## انظر أيضًا

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
