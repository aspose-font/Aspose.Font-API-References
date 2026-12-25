---
title: "طريقة System::setter_post_decrement_wrap"
linktitle: "setter_post_decrement_wrap"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::setter_post_decrement_wrap. يترجم المترجم تعبيرات ما بعد الإنقاص في C#''s التي تستهدف خاصية الكائن التي لها setter و getter معرفة، إلى استدعاء هذه الدالة (إصدار للـ const getter) في C++."
type: docs
weight: 39700
url: /ar/cpp/system/setter_post_decrement_wrap/
---
## System::setter_post_decrement_wrap(Host *const, T(HostConstGet::*)() const, void(HostSet::*)(T)) method


المترجم يترجم تعبيرات ما بعد الإنقاص في C#'s التي تستهدف خاصية الكائن التي لها setter و getter معرفة، إلى استدعاء هذه الدالة (إصدار للـ const getter).

```cpp
template<typename T,typename Host,typename HostConstGet,typename HostSet> std::enable_if<std::is_base_of<HostConstGet, Host>::value &&std::is_base_of<HostSet, Host>::value, T>::type System::setter_post_decrement_wrap(Host *const host, T(HostConstGet::*pGetter)() const, void(HostSet::*pSetter)(T))
```


| معامل | الوصف |
| --- | --- |
| T | نوع الخاصية. |
| Host | - فئة الكائن المراد تعديلها |
| HostConstGet | - الـ Host نفسه، أو نوعه الأساسي، حيث تم تعريف getter الخاصية. |
| HostSet | - Host نفسه، أو نوعه الأساسي، حيث تم تعريف مُعيّن الخاصية |

| معامل | نوع | الوصف |
| --- | --- | --- |
| host | Host *const | مثيل لاستدعاء getters و setters له. |
| pGetter | T(HostConstGet::*)() const | مؤشر دالة يشير إلى دالة getter للخاصية |
| pSetter | void(HostSet::*)(T) | مؤشر دالة يشير إلى دالة setter للخاصية |

### ReturnValue

قيمة الخاصية قبل الزيادة

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_post_decrement_wrap(Host *const, T(HostGet::*)(), void(HostSet::*)(T)) method


المترجم يترجم تعبيرات ما بعد الإنقاص في C#'s التي تستهدف خاصية الكائن التي لها setter و getter معرفة، إلى استدعاء هذه الدالة (إصدار للـ non-const getter).

```cpp
template<typename T,typename Host,typename HostGet,typename HostSet> std::enable_if<std::is_base_of<HostGet, Host>::value &&std::is_base_of<HostSet, Host>::value, T>::type System::setter_post_decrement_wrap(Host *const host, T(HostGet::*pGetter)(), void(HostSet::*pSetter)(T))
```


| معامل | الوصف |
| --- | --- |
| T | نوع الخاصية. |
| Host | - فئة الكائن المراد تعديلها |
| HostGet | - الـ Host نفسه، أو نوعه الأساسي، حيث تم تعريف getter الخاصية. |
| HostSet | - Host نفسه، أو نوعه الأساسي، حيث تم تعريف مُعيّن الخاصية |

| معامل | نوع | الوصف |
| --- | --- | --- |
| host | Host *const | مثيل لاستدعاء getters و setters له. |
| pGetter | T(HostGet::*)() | مؤشر دالة يشير إلى دالة getter للخاصية |
| pSetter | void(HostSet::*)(T) | مؤشر دالة يشير إلى دالة setter للخاصية |

### ReturnValue

قيمة الخاصية قبل الزيادة

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_post_decrement_wrap(T(*)(), void(*)(T)) method


المترجم يترجم تعبيرات ما بعد الإنقاص في C#'s التي تستهدف خاصية الصنف التي لها setter و getter معرفة، إلى استدعاء هذه الدالة.

```cpp
template<typename T> T System::setter_post_decrement_wrap(T(*pGetter)(), void(*pSetter)(T))
```


| معامل | الوصف |
| --- | --- |
| T | نوع الخاصية |

| معامل | نوع | الوصف |
| --- | --- | --- |
| pGetter | T(*)() | مؤشر دالة يشير إلى دالة getter الحرة للخاصية |
| pSetter | void(*)(T) | مؤشر دالة يشير إلى دالة setter الحرة للخاصية |

### ReturnValue

قيمة الخاصية قبل الزيادة

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
