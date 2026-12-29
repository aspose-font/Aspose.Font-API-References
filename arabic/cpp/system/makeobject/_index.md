---
title: "System::MakeObject طريقة"
linktitle: "إنشاء كائن"
second_title: "Aspose.Font لـ C++"
description: "System::MakeObject طريقة. ينشئ كائنًا على الكومة ويعيد مؤشرًا مشتركًا إليه في C++."
type: docs
weight: 26400
url: /ar/cpp/system/makeobject/
---
## System::MakeObject(Args\&&...) method


ينشئ كائنًا على الكومة ويعيد مؤشرًا مشتركًا إليه.

```cpp
template<class T,class ...> std::enable_if<IsSmartPtr<T>::value, T>::type System::MakeObject(Args &&... args)
```


| معامل | الوصف |
| --- | --- |
| T | [SmartPtr](../smartptr/) إلى الفئة المراد إنشاء مثيل لها. |
| Args | أنواع معاملات المُنشئ. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| args | Args\&&... | معاملات المُنشئ. |

### ReturnValue

[SmartPtr](../smartptr/) to newly created object, always in shared mode.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeObject(Args\&&...) method


ينشئ كائنًا على الكومة ويعيد مؤشرًا مشتركًا إليه.

```cpp
template<class T,class ...> std::enable_if<!IsSmartPtr<T>::value, SmartPtr<T>>::type System::MakeObject(Args &&... args)
```


| معامل | الوصف |
| --- | --- |
| T | الفئة المراد إنشاء مثيل لها. |
| Args | أنواع معاملات المُنشئ. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| args | Args\&&... | معاملات المُنشئ. |

### ReturnValue

[SmartPtr](../smartptr/) to newly created object, always in shared mode.

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
