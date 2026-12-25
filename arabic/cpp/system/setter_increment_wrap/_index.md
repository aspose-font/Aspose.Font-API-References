---
title: "طريقة System::setter_increment_wrap"
linktitle: "setter_increment_wrap"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::setter_increment_wrap. المترجم يترجم تعبيرات الزيادة في C#''s التي تستهدف خاصية الفئة التي لديها setter و getter معرفين، إلى استدعاء هذه الدالة في C++."
type: docs
weight: 39500
url: /ar/cpp/system/setter_increment_wrap/
---
## System::setter_increment_wrap(Host *const, T(HostGet::*)(), void(HostSet::*)(T)) method


المترجم يترجم تعبيرات الزيادة في C#'s التي تستهدف خاصية الفئة التي لديها setter و getter معرفين، إلى استدعاء هذه الدالة.

```cpp
template<typename T,typename Host,typename HostGet,typename HostSet> std::enable_if<std::is_base_of<HostGet, Host>::value &&std::is_base_of<HostSet, Host>::value, T>::type System::setter_increment_wrap(Host *const host, T(HostGet::*pGetter)(), void(HostSet::*pSetter)(T))
```


| معامل | الوصف |
| --- | --- |
| T | نوع الخاصية |
| Host | - فئة الكائن المراد تعديلها |
| HostGet | - الـ Host نفسه، أو نوعه الأساسي، حيث تم تعريف getter الخاصية. |
| HostSet | - Host نفسه، أو نوعه الأساسي، حيث تم تعريف مُعيّن الخاصية |

| معامل | نوع | الوصف |
| --- | --- | --- |
| host | Host *const | مؤشر إلى كائن خاصيته ستُزاد. |
| pGetter | T(HostGet::*)() | مؤشر دالة يشير إلى طريقة getter للخاصية. |
| pSetter | void(HostSet::*)(T) | مؤشر دالة يشير إلى طريقة setter للخاصية. |

### ReturnValue

القيمة التي تم زيادة الخاصية إليها.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_increment_wrap(T(*)(), void(*)(T)) method


المترجم يترجم تعبيرات الزيادة في C#'s التي تستهدف خاصية الفئة التي لديها setter و getter معرفين، إلى استدعاء هذه الدالة.

```cpp
template<typename T> T System::setter_increment_wrap(T(*pGetter)(), void(*pSetter)(T))
```


| معامل | الوصف |
| --- | --- |
| T | نوع الخاصية |

| معامل | نوع | الوصف |
| --- | --- | --- |
| pGetter | T(*)() | مؤشر دالة يشير إلى دالة getter الحرة للخاصية |
| pSetter | void(*)(T) | مؤشر دالة يشير إلى دالة setter الحرة للخاصية |

### ReturnValue

القيمة التي تم زيادة الخاصية إليها.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
