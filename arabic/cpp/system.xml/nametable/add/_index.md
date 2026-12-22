---
title: "طريقة System::Xml::NameTable::Add"
linktitle: "إضافة"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::NameTable::Add. تقوم بتجزيء السلسلة المحددة وتضيفها إلى NameTable في C++."
type: docs
weight: 200
url: /ar/cpp/system.xml/nametable/add/
---
## NameTable::Add(const ArrayPtr\<char16_t\>\&, int32_t, int32_t) method


تجزئ السلسلة المحددة وتضيفها إلى [NameTable](../).

```cpp
const String & System::Xml::NameTable::Add(const ArrayPtr<char16_t> &key, int32_t start, int32_t len) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| key | const ArrayPtr\<char16_t\>\& | مصفوفة الأحرف التي تحتوي على السلسلة المراد إضافتها. |
| start | int32_t | الفهرس الصفري داخل المصفوفة الذي يحدد الحرف الأول في السلسلة. |
| len | int32_t | عدد الأحرف في السلسلة. |

### ReturnValue

السلسلة المذرة أو السلسلة الموجودة إذا كانت موجودة بالفعل في [NameTable](../). إذا كان **len** صفرًا، يتم إرجاع [String::Empty](../../../system/string/empty/).

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [NameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## NameTable::Add(const String\&) method


تجزئ السلسلة المحددة وتضيفها إلى [NameTable](../).

```cpp
const String & System::Xml::NameTable::Add(const String &key) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| key | const String\& | السلسلة المراد إضافتها. |

### ReturnValue

السلسلة المذرة أو السلسلة الموجودة إذا كانت موجودة بالفعل في [NameTable](../).

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [NameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
