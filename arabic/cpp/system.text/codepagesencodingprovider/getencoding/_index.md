---
title: "طريقة System::Text::CodePagesEncodingProvider::GetEncoding"
linktitle: "GetEncoding"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Text::CodePagesEncodingProvider::GetEncoding. تحصل على الترميز المرتبط بالاسم المحدد في C++."
type: docs
weight: 200
url: /ar/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


يحصل على الترميز المرتبط بالاسم المحدد.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | const String\& | اسم الترميز المراد استرجاعه. |

### ReturnValue

مؤشر مشترك إلى كائن [Encoding](../../encoding/) المرتبط بالاسم المحدد، أو nullptr إذا لم يكن الترميز مدعومًا من قبل هذا الموفر.
## ملاحظات



يتجاوز طريقة الفئة الأساسية لتوفير حل الترميز الخاص بصفحة الترميز.

## انظر أيضًا

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


يحصل على الترميز المرتبط بمعرف صفحة الشيفرة المحدد.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| صفحة الترميز | int | معرف صفحة الترميز للترميز المراد استرجاعه. |

### ReturnValue

مؤشر مشترك إلى كائن [Encoding](../../encoding/) المرتبط بصفحة الترميز المحددة، أو nullptr إذا لم يكن الترميز مدعومًا من قبل هذا الموفر.
## ملاحظات



يتجاوز طريقة الفئة الأساسية لتوفير حل الترميز الخاص بصفحة الترميز.

## انظر أيضًا

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
