---
title: "طريقة System::setter_wrap"
linktitle: "setter_wrap"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::setter_wrap. تحميل زائد لدوال الضبط للنسخة المثيلة مع تحويل النوع في C++."
type: docs
weight: 40300
url: /ar/cpp/system/setter_wrap/
---
## System::setter_wrap(Host *const, void(HostSet::*)(T2), T) method


تحميل زائد لدوال الضبط للنسخة المثيلة مع تحويل النوع.

```cpp
template<typename T,typename T2,typename Host,typename HostSet> std::enable_if<std::is_base_of<HostSet, Host>::value, T>::type System::setter_wrap(Host *const host, void(HostSet::*pSetter)(T2), T value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة. |
| T2 | النوع المتوقع من دالة الضبط. |
| Host | نوع النسخة. |
| HostSet | - المضيف نفسه، أو نوعه الأساسي، حيث تم تعريف الضابط الخاص بالخاصية. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| host | Host *const | [Object](../object/) لاستدعاء دالة الضبط الخاصة به. |
| pSetter | void(HostSet::*)(T2) | مرجع دالة الضبط. |
| القيمة | T | القيمة المراد ضبطها. |

### ReturnValue

ضبط القيمة.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_wrap(void(*)(T2), T) method


تحميل زائد لدوال الضبط الثابتة مع تحويل النوع.

```cpp
template<typename T,typename T2> T System::setter_wrap(void(*pSetter)(T2), T value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة. |
| T2 | النوع المتوقع من دالة الضبط. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| pSetter | void(*)(T2) | مرجع دالة الضبط الثابت. |
| القيمة | T | القيمة المراد ضبطها. |

### ReturnValue

ضبط القيمة.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
