---
title: "طريقة System::ICustomFormatter::Format"
linktitle: "Format"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ICustomFormatter::Format. تُرجع تمثيلًا نصيًا لقيمة يمثلها الكائن الحالي باستخدام التنسيق المحدد في C++."
type: docs
weight: 100
url: /ar/cpp/system/icustomformatter/format/
---
## ICustomFormatter::Format method


يرجع تمثيلاً نصيًا لقيمة يُمثّلها الكائن الحالي باستخدام التنسيق المحدد.

```cpp
virtual System::String System::ICustomFormatter::Format(System::String format, System::SharedPtr<System::Object> arg, System::SharedPtr<System::IFormatProvider> formatProvider)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| صيغة | System::String | تنسيق السلسلة |
| arg | System::SharedPtr\<System::Object\> | الكائن المراد تنسيقه |
| formatProvider | System::SharedPtr\<System::IFormatProvider\> | الكائن الذي يوفر معلومات التنسيق |

### ReturnValue

التمثيل النصي لـ **arg** المُنسق وفقًا للتنسيق المحدد بواسطة **format** و **formatProvider**

## انظر أيضًا

* Class [String](../../string/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [Object](../../object/)
* Class [IFormatProvider](../../iformatprovider/)
* Class [ICustomFormatter](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
